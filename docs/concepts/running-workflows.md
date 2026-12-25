---
sidebar_label: Running Workflows
sidebar_position: 2
---

# Running Workflows

A wfspec says *what* should happen. It says nothing about *how* the run is dispatched —
whether it becomes a durable distributed workflow, a single retryable unit of work, or a function
call in a server process. That choice is made per run, through **execute options**, and the same
spec works under all of them. You do not rewrite a workflow to move it.

This separation is deliberate. Durability is not free: every step of a durable workflow is recorded,
marshalled, and replayable, which costs latency and imposes payload limits. Some workflows need all
of it. Many are idempotent request-response operations that would rather be fast. Run your workflow
in-memory while you are writing it, and durably when it matters.

---

## One engine, two ways to dispatch activities

Every wfspec is interpreted by the same Moco engine. What changes from run to run is how the engine
dispatches the activities in it:

- **Temporal mode.** The engine runs as a Temporal workflow and dispatches each activity to Temporal
  workers — usually a remote worker, or locally in the workflow's own worker (see
  [Local or remote activity dispatch](#local-or-remote-activity-dispatch)). Temporal records the
  input and output of every step.
- **In-memory mode.** The engine executes activities locally, in its own process. Nothing is
  recorded.

The `execute_mode` option of a run decides which of the two the engine uses, and where the engine
itself runs:

| `execute_mode` | Activities | Where the engine runs | Durability | `start` / `status` / `cancel` | Retry policies | Best for |
|---|---|---|---|---|---|---|
| `workflow` (default) | Temporal mode: dispatched to workers | As a Temporal workflow | Every step recoverable | Yes | Honored | Long-running, event-driven, or business-critical workflows |
| `standalone-activity` | In-memory mode: local, in-process | Inside one Temporal activity on a worker | Whole run only — a restart begins from the top | Yes | Run level only | Idempotent workflows moving large data or doing CPU-bound work |
| `in-memory` | In-memory mode: local, in-process | In the calling process — the Moco server or an embedding app | None | No | Ignored | Idempotent, short, latency-sensitive workflows; tests |

A wfspec also runs in in-memory mode when another workflow runs it as an activity, with
[`builtin.execute_workflow`](./child-workflows.md#running-a-workflow-as-an-activity).

### Picking a mode

From the CLI, `--in-memory` and `--activity` pick the two in-memory modes; without either you get
`workflow`:

```bash
moco run src/hello-moco.yaml                 # workflow: durable, distributed
moco run src/etl.yaml --activity             # standalone-activity: one durable unit
moco run src/lookup.yaml --in-memory         # in-memory: fast, no durability
moco test --in-memory                        # the usual choice for a mocked suite
```

Through the API, it is the `execute_mode` option:

```json
{ "options": { "execute_mode": "in-memory" } }
```

---

## `workflow` — durable distributed execution

The default. The wfspec runs as a Temporal workflow on the open-source
[Temporal](https://temporal.io) platform, and each activity in it is dispatched to a worker as a
separate Temporal activity. You never write Temporal code — the wfspec is the whole interface. What
you get from it:

**Durable execution.** Every activity's input and output is recorded in an event history. If the
worker running your workflow dies, another one replays the history, rebuilds the state exactly, and
continues from the last completed step. Your workflow contains no checkpointing logic because it
does not need any.

**Free waiting.** A workflow blocked on `wait_for` or a long timer is not occupying a process. It
can wait days for a human to click approve.

**Retries that mean something.** An activity that fails transiently is retried according to its
retry policy, with exponential backoff, without the workflow knowing. Only a final failure reaches
your logic.

**Scale and isolation.** Activities run on workers, separately from workflow orchestration, so you
add throughput by adding workers. Some activity types run on dedicated workers — `claude_agent.*`
has its own, so a long agent run cannot starve ordinary activity traffic.

**Temporal semantics for children.** `sync`, `async` and `detached` child workflows map directly
onto the corresponding Temporal concepts, so retries, timeouts, and cancellation all behave the way
Temporal's do.

**A history you can inspect.** Every run has a complete event log, which is what `moco history`
reads.

Use it unless you have a specific reason not to.

### Local or remote activity dispatch

An individual activity can run in the workflow's own worker instead of being dispatched to another
one:

```yaml
- activity:
    type: builtin.delay
    input:
      duration: 1s
    options:
      execute_locally: true
```

This is worth it when the work is shorter than the queue round trip would be. It is not free: a
local activity blocks the workflow while it runs, and skips the dispatch machinery that would
otherwise retry it.

Some activities already do this for you. Short built-ins like `builtin.now` and `builtin.delay` do
it for speed. Every `selenium.*` and `playwright.*` activity does it for correctness — a browser
session only exists in the process that opened it, so the whole session has to stay on one worker.
Details, and the reason not to override it, are in
[Activities that are already local by default](./activities.md#activities-that-are-already-local-by-default).

---

## `standalone-activity` — one durable unit

The whole wfspec runs as a **single** Temporal activity rather than as a workflow. Temporal knows
about the run, can retry it, and can time it out — but it knows nothing about what happens inside.
Inside that one activity the engine runs in in-memory mode: intermediate state is not persisted, so
an interruption restarts the wfspec from the beginning rather than resuming mid-way.

What you gain is everything the per-step recording costs:

- No marshalling of intermediate results through the Temporal history
- No activity payload size limit on data passed between steps
- Substantially lower overhead for workflows with many small steps

That makes it the right mode for a data-heavy or CPU-bound workflow — one that pulls a large
dataframe, transforms it across several steps, and writes it somewhere. Passing that dataframe
between steps as Temporal activity payloads is exactly what you want to avoid.

Because a restart re-runs the whole spec, the workflow should be **idempotent**. Child workflows and
events behave as described in
[Child workflows and events in in-memory mode](#child-workflows-and-events-in-in-memory-mode).

Long runs in this mode heartbeat so Temporal can detect a dead worker: `heartbeat_timeout_sec` and
`heartbeat_interval_sec` default to 60 s and 20 s, and both are overridable through `retry_policy`.

---

## `in-memory` — no durable run

The engine runs in the calling process — the Moco server, or a desktop application embedding the
engine — and executes every activity there. Nothing is recorded, nothing is distributed, and
nothing survives a crash.

This is the micro-service shape: a workflow used as a request-response endpoint, where the caller is
going to retry on failure anyway and every millisecond of orchestration overhead is visible in the
response time. It is also the mode tests run in, since it needs no infrastructure.

The trade-offs are absolute rather than gradual:

- No durability, no recovery, no replay — a crash loses the run.
- No workflow ID to address, so `moco start`, `status`, `cancel`, `terminate`, and `history` are
  unavailable. The API returns `400` rather than failing quietly.
- Retry policies are ignored entirely — activities get one attempt.
- Activities run in-process on the server, not on a worker.
- `sync`, `async` and `detached` children, and events to other workflows, still go to Temporal, but
  the run can't receive events from other workflows (see
  [Child workflows and events in in-memory mode](#child-workflows-and-events-in-in-memory-mode)).

None of that matters for a short, idempotent workflow whose caller will retry anyway — and for that
shape, skipping the orchestration overhead is a real win.

---

## Child workflows and events in in-memory mode

There are three ways a wfspec ends up running in in-memory mode:

| Use case | Where it runs | Started by |
|----------|---------------|------------|
| 1. Run in memory (`execute_mode: in-memory`) | The Moco server process | A client: CLI `--in-memory`, REST API, MCP |
| 2. Run as a standalone activity (`execute_mode: standalone-activity`) | A single activity on a Moco worker | A client: CLI `--activity`, REST API, MCP |
| 3. Run as an activity ([`builtin.execute_workflow`](./child-workflows.md#running-a-workflow-as-an-activity)) | A single activity on a Moco worker | A task inside another workflow |

In all three, the wfspec being run is not itself a Temporal workflow. In cases 2 and 3 it runs on a
worker, inside Temporal's activity, but that activity is only a container: what happens in it is
in-memory execution. It can still **start** Temporal workflows and **send** events to them. It
can't **receive** events from them. These constructs behave differently:

| Construct | `workflow` mode | In-memory mode (all three cases) |
|-----------|-----------------|----------------------------------|
| `sync` child | A real child workflow, with its own history, timeout and retries | The same: a Temporal workflow, and the parent waits for its result |
| `async` child | Starts the child and carries on; the parent gets the child's `workflow_id` | The same, and the child is terminated when the run ends |
| `detached` child | Starts the child, which outlives the parent | The same |
| `emit_event` to another workflow | Delivered as a Temporal signal to the `target_workflow_id` | The same: delivered as a Temporal signal |
| `emit_event` with `entity_workflow` (start-or-signal) | Starts the entity, or delivers to the running one | The same |
| `request` to another workflow | Sends the request and sleeps durably until the reply arrives | **Fails** at that task: the reply could not reach the run |
| `wait_for` an event from another workflow | The workflow sleeps durably until the event arrives | Nothing outside the process can reach the run, so the wait runs until its timeout |

Events a workflow sends to itself, and state machines driven by them, work the same in every mode.

An in-memory run's children and events go to the Temporal service that the Moco server or worker
is configured with. When no Temporal service is configured, which is the case for local test
runs, `sync`, `async` and `detached` children run **inline** in-process, events go only to runs in
the same process, and entity start-or-signal fails.

So a wfspec that does any of the following belongs in `workflow` mode, and so does any wfspec that
calls one through a child workflow, because in-memory mode covers the whole subtree:

- waits for events from, or sends a `request` to, another running workflow
- needs its own retries and durable history across its child workflows

Case 3 is how to move only part of a run out of `workflow` mode. The parent stays a durable
workflow, with all of the above available to it; the limits apply only to the child it runs as an
activity, and to that child's own children.

---

## Choosing a mode

Start with `workflow`. Move a workflow to `standalone-activity` when per-step recording is
measurably in your way — large intermediate payloads or a very high step count — and the workflow
is idempotent. Move to `in-memory` when the workflow is short, idempotent, and latency is the
dominant concern.

A workflow that waits on events, signals other workflows, starts children that must run on their
own, runs for hours, or must not be re-executed from the top belongs in `workflow` mode regardless
of how attractive the other two look.

---

## Writing mode-agnostic workflows

Most wfspecs already are. The few things worth knowing:

**Push side effects into activities.** Orchestration logic — conditions, loops, assignments — is
replayed when a workflow recovers. Anything that touches the outside world belongs in an activity,
where its result is recorded once and reused on replay. Writing files or calling APIs from an
expression is the way to get surprising behaviour after a worker restart.

**Read the clock with `now()`.** The `now()` and `uuid4()` helpers are replay-safe: in `workflow`
mode they come from the workflow's deterministic clock and random source. `dt.datetime.now()` does
not, so a replay can see a different value from the original run.

**Assume activities may run more than once.** With retries enabled, they will. Prefer idempotent
operations — upserts over inserts, `PUT` over `POST`, or an idempotency key.

**Set retry policies where they matter, and expect them to be ignored in-memory.** A test run that
passes in-memory has not exercised your retry configuration.

---

## Execute options

Execute options travel alongside the run, not inside the spec — the same wfspec can be run in a
different mode, at a different tier, with a different timeout, under a different trace, without
being edited. The workflow's version is not an option either: it is the version of the package the
wfspec was published in, picked by name resolution (see [Releasing and Sharing](./release-and-sharing.md)).

| Option | Purpose |
|--------|---------|
| `execute_mode` | Dispatch mode: `workflow`, `standalone-activity`, or `in-memory` |
| `tier` | Execution stage — `dev`, `beta`, `prod`. Decides which deployed version a name resolves to |
| `workflow_id` | The run's address. Generated when omitted |
| `trace_id` | Correlation ID shared with every child workflow. Generated when omitted |
| `debug_mode` | Enable `debug_info` mocks and run child workflows from local content. Not needed for streaming: `#` variables and activity progress always stream |
| `enable_otel_trace` | Emit OpenTelemetry spans |
| `catch_exception` | Return the error as the run's result instead of failing the run. Top-level runs only — inside a workflow, handle a child's failure with `on_error` |
| `retry_policy` | Timeout and retry configuration for the run |
| `entity_workflow_args` | Entity-workflow configuration — see [Entity workflows](#entity-workflows) |

### Identity: `trace_id` and `workflow_id`

`trace_id` identifies a *logical operation*. It is inherited by every child workflow, so one trace
ID gathers a parent and its whole subtree in logs and traces. `workflow_id` identifies a *single
instance*, and is the handle for status, cancel, and terminate.

Both are generated when omitted. Supply them when Moco is one step in a larger system and you want
your own request ID to follow the work through it. A generated workflow ID has the form
`{workflow_name}:{version}:{user_id}:{trace_id}`.

### `retry_policy`

`retry_policy` configures the run as a whole:

```yaml
retry_policy:
  timeout_sec: 600          # overall run timeout; 24 hours when unset
  max_attempts: 3           # 0 means unlimited; workflows default to 1
  initial_interval_sec: 1
  backoff_coefficient: 2.0
  maximum_interval_sec: 60
  non_retryable_error_types: ["ValidationError"]
```

Workflows default to a **single attempt**. Moco does not retry a whole workflow by default because
the useful retry boundary is almost always the individual activity — retrying the workflow would
re-run everything that already succeeded. Set `max_attempts` at the workflow level only when the
whole spec is idempotent.

This run-level policy is passed by the caller and is not part of the spec, so its values are plain
numbers, never expressions.

Individual activities carry their own retry policy in the spec — `options.retry_policy` on the
`activity` task, over a document-wide default in
`header.metadata.default_activity_options.retry_policy` — and that is the level to tune first:

```yaml
header:
  schema_version: 2.0.0
  workflow_name: fetch-report
  metadata:
    default_activity_options:
      retry_policy:
        timeout_sec: 60
        max_attempts: 3

input:
  fast: false

main:
  task_name: fetch
  activity:
    type: http.request
    input:
      method: GET
      url: https://example.com/report
    options:
      retry_policy:
        max_attempts: 5        # overrides the default, key by key
        timeout_sec: '{{ 30 if fast else 120 }}'   # spec-level fields may be expressions
```

See the [`activity` task](../reference/statements.md). Activity retry policies are honored only
when activities are dispatched to Temporal workers; in-memory mode ignores them.

### Tiers

`tier` selects the deployment stage a workflow **name** resolves through. The same call —
`{"name": "hello-moco"}` — reaches the `dev` version or the `prod` version depending on the tier,
which is how a workflow is promoted without any caller changing. It is also visible to the workflow
itself as `__sys_info__.tier`, so a spec can point at a staging endpoint when it is not running in
production.

---

## Entity workflows

An **entity workflow** is a long-lived workflow instance that represents one domain object — an
order, a device, a user session — and is addressed by a deterministic ID rather than started afresh
each time. It stays alive waiting for events, keeps state across interactions, and typically has a
[state machine](./state-machines.md) as its `main`.

The pattern is the Actor Model expressed in workflows: instead of a database row plus handlers that
load and save it, the entity *is* a running workflow holding its own state.

Two things make it work:

**A deterministic workflow ID.** `order-entity:ORD-001` is the entity's address. Anyone who knows
the order ID can reach the instance.

**Start-or-signal.** Setting `is_entity_workflow` tells Moco to use Temporal's *use existing*
conflict policy: starting a workflow whose ID is already running delivers the event to the running
instance instead of failing. Callers do not have to know, or check, whether the entity is alive.

```json
{
  "options": {
    "workflow_id": "order-entity:ORD-001",
    "entity_workflow_args": {
      "is_entity_workflow": true,
      "signal_name": "order_events",
      "signal_input": {
        "event_type": "add_item",
        "data": { "sku": "WIDGET-A", "price": 10 }
      }
    }
  }
}
```

`signal_name` is the topic the entity's state machine listens on (its `event_source_topic`), and
`signal_input` is the event delivered atomically with the start — so the first command is never
lost to a race between starting the entity and sending to it.

Entity workflows require `execute_mode: "workflow"`; `workflow_id` must be set explicitly. A
workflow that starts or signals an entity can run in any mode: from an `in-memory` or
`standalone-activity` run, the start-or-signal goes to Temporal as well (see
[Child workflows and events in in-memory mode](#child-workflows-and-events-in-in-memory-mode)).

From inside a workflow, the same start-or-signal is an `emit_event` task with an `entity_workflow`
block. `target_workflow_id` is the entity's address:

```yaml
- task_name: add-item
  emit_event:
    topic: order_events
    event_type: add_item
    target_workflow_id: "order-entity:{{ order_id }}"
    data:
      sku: WIDGET-A
      price: 10
    entity_workflow:
      ref: order-entity
      input:
        order_id: "{{ order_id }}"
```

See [Events](./events.md#starting-an-entity-workflow-signal-with-start).

An entity that lives long enough will accumulate event history. Give its state machine a
[`checkpoint_policy`](./state-machines.md#long-running-machines), or use a `checkpoint` task in a
looping workflow, to continue as new and keep the history bounded.

---

## Where runs are started from

The same three modes and the same options are available from every entry point:

| Entry point | How |
|-------------|-----|
| [CLI](../guides/use-moco-cli.md) | `moco run` / `moco start`, with `--in-memory`, `--activity`, `--tier`, `--debug` |
| [REST API](../guides/run-moco-workflow-through-api.md#openapi) | `POST /api/workflow/execute` with an `options` object |
| [MCP](../guides/run-moco-workflow-through-api.md#mcp) | `execute_workflow` / `start_workflow` tools |
| Web console | Run a deployed workflow from its wfspec page |
| Another workflow | A [`workflow` task](./child-workflows.md#per-child-options), passing `options` |

---

## Next steps

- [Running Workflows Through the API](../guides/run-moco-workflow-through-api.md) — wire format
- [Using the Moco CLI](../guides/use-moco-cli.md) — the same options as flags
- [Activities](./activities.md) — retries, timeouts, caching, and local execution
- [Composing Workflows](./child-workflows.md) — child modes and running a workflow as an activity
- [State Machines](./state-machines.md) — the usual `main` of an entity workflow
- [Testing Workflows](../guides/testing.md) — why suites run in-memory
- [Deploying on Kubernetes](../guides/kubernetes-deployment.md) — running the Temporal side yourself
