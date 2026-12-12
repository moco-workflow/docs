---
sidebar_label: Worker Affinity
sidebar_position: 7
---

# Keep a Workflow Run on One Worker

On the Temporal runtime, a workflow's activities are normally shared out across the worker pool:
every step is put on a queue and picked up by whichever worker is free. That is what you want for
most workflows, because the steps hand their data to each other through the workflow, not
through the machine they ran on.

Some workflows can't work that way, because their steps share something that only exists on
one machine:

- **Files on local disk.** One step downloads into a scratch directory, the next step processes
  the file, and a third uploads the result and cleans up.
- **A process-level session.** A browser opened by one step and driven by the next ones, or a
  connection, cache or loaded model that later steps reuse.
- **Host-bound tools.** A step sets up something on the host (a checkout, a build directory, a
  local service) that later steps use.

For these, every step of a run has to execute on the **same worker**. This guide shows how to get
that with one header setting, and what its limits are.

## The setting

Make every activity a *local* activity:

```yaml
header:
  schema_version: 2.0.0
  workflow_name: my-workflow
  metadata:
    default_activity_options:
      execute_locally: true
```

A local activity isn't put on the shared queue. It runs inside the worker that is running the
workflow itself. `default_activity_options` sets the default for every `activity` task in the
document, so this one setting keeps all the steps of a run on the worker that runs it.
See [Default activity options](../reference/workflowspec-reference.md#default-activity-options)
for how the default combines with each activity's own `options`.

The setting matters only on the Temporal runtime. On the in-memory runtime the whole run is
already a single process.

## Example: a scratch-directory pipeline

Each step below reads what the step before it left on disk, so they must all run on one machine:

```yaml
header:
  schema_version: 2.0.0
  workflow_name: scratch-pipeline
  metadata:
    default_activity_options:
      execute_locally: true            # every activity runs on the worker running this workflow
      retry_policy:
        max_attempts: 3
        timeout_sec: 120

input:
  source_url: https://example.com/data.csv

output: '{{ summary }}'

main:
  tasks:
    - task_name: make-scratch-dir
      activity:
        type: shell.run
        input:
          command: mktemp -d
          check: true
      output:
        set:
          - work_dir: '{{ _["stdout"].strip() }}'

    - task_name: download
      activity:
        type: shell.run
        input:
          command: 'curl -fsSL "$SOURCE_URL" -o data.csv'
          env:
            SOURCE_URL: '{{ source_url }}'
          cwd: '{{ work_dir }}'
          check: true

    - task_name: summarize
      activity:
        type: shell.run
        input:
          command: wc -l < data.csv
          cwd: '{{ work_dir }}'
          check: true
      output:
        set:
          - summary: '{{ {"rows": int(_["stdout"].strip())} }}'

    - task_name: clean-up
      activity:
        type: shell.run
        input:
          command: 'rm -rf "$WORK_DIR"'
          env:
            WORK_DIR: '{{ work_dir }}'
```

Without `execute_locally: true`, `download` could run on one worker and `summarize` on another,
and `summarize` would fail with `data.csv` not found.

### Letting one step run anywhere

An activity's own `options` wins over the default. To send a step that doesn't depend on local
state back to the shared pool, for example a slow API call you'd rather not run inside the
workflow's worker, turn the setting off for that step only:

```yaml
    - task_name: notify
      activity:
        type: http.request
        input:
          method: POST
          url: https://hooks.example.com/done
          json_data: { rows: '{{ summary["rows"] }}' }
        options:
          execute_locally: false       # this step may run on any worker
```

## What "the same worker" means

A worker is one **worker process**. A deployment can run several worker processes in one
container (`MOCO_WORKER_COUNT`), and usually runs several containers or pods. Worker affinity
pins a run to one process. Files on that container's disk are therefore available to every
step. Memory belongs to the process: a session or cache built in memory is only reachable from
the process that built it.

## Limits

### A run can move to another worker

The worker that runs the workflow keeps the run in its cache, and Temporal sends the run's next
steps back to that worker. The run moves to a different worker when:

- the worker restarts, crashes or is redeployed
- the worker drops the run from its cache, for example because it is running many workflows at once
- the worker is too busy to pick up the run's next step within a few seconds

After a move, the steps that already finished are not run again: their results come from the
run's history. The remaining steps run on the new worker, which doesn't have the old worker's
files or sessions. A run that waits a long time between steps (`wait_for`, `request`, long
delays, a state machine waiting for events) is more likely to move.

To cope with this:

- **Keep pinned runs short.** Affinity is dependable for a run that does its work in one go. It
  is weak for a run that pauses for hours.
- **Fail clearly when the state is gone.** A step that finds its file or session missing should
  fail with a clear error (`check: true` above does this), not carry on with bad data.
- **Make the run restartable.** Design the steps so that running the workflow again from the
  start is safe, and let the caller retry the whole run.

### Child workflows

- **Functions** (`workflow: {function: ...}`) are part of the same document and use its
  `default_activity_options`, so their activities stay local too.
- **Inline child workflows** (the default `mode`) run on the same worker, but a child is its own
  document, and its activities follow *its* header. Set `default_activity_options.execute_locally`
  in the child as well.
- **`sync`, `async` and `detached` children** are separate workflow runs and may start on any
  worker. Don't use them for steps that need the parent's local state.

If a group of steps must run together on one machine no matter what, run them as a child
workflow through the [`builtin.execute_workflow`](../reference/activities/builtin-core.md#builtinexecute_workflow) activity,
made local. The whole child then runs inside a single activity on this worker, start to finish.
The trade-off: a crash in the middle reruns the whole child, not just the step that was cut off.

### Activities served by another worker type

Some activities run only on their own type of worker, for example `claude_agent.query` and
`opencode_agent.query`. They always leave the workflow's worker, whatever `execute_locally`
says. Pass them what they need as input instead of relying on local files.

### Local activities share the worker with the workflow

A local activity runs inside the workflow's worker, so a long or CPU-heavy step slows down the
other workflows on that worker:

- Give every step a `retry_policy.timeout_sec`. A local activity has no heartbeat deadline, so
  the timeout is what stops a hung step.
- Retries still apply. They run on the same worker, unless the run has moved in between.
- If only a few steps need the shared state, pin just those (`execute_locally: true` on each)
  rather than the whole document.

## Checklist

- `default_activity_options.execute_locally: true` in the header of every document whose steps
  share local state, inline children included
- `execute_locally: false` only on steps that don't touch that state
- No `sync`/`async`/`detached` child, or other worker type, in the middle of the stateful steps
- A `timeout_sec` on every step
- Steps that fail clearly when the local state is missing, and a run that is safe to start again
