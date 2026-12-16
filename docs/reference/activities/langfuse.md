---
sidebar_label: Langfuse
---

# Langfuse Activities

Four activities connect a workflow to [Langfuse](https://langfuse.com), for LLM evaluation and for
reading traces back:

- **`langfuse.run_experiment`** — *offline* evaluation. Replays a Langfuse dataset where the task
  and each evaluator are themselves moco workflows.
- **`langfuse.create_score`** — *online* evaluation. Attaches scores to the trace of the workflow
  that is running right now.
- **`langfuse.list_traces`** — finds traces by tag, name, user, session or time range.
- **`langfuse.get_trace`** — reads one trace back (its spans, errors, scores, latency and cost)
  in a compact form, so a workflow or an agent can diagnose a run that went wrong.

## Setup

Credentials come from the activity input or, when omitted, from the environment:

| Input field | Environment variable |
| --- | --- |
| `public_key` | `LANGFUSE_PUBLIC_KEY` |
| `secret_key` | `LANGFUSE_SECRET_KEY` |
| `base_url` | `LANGFUSE_BASE_URL` |

A missing value is a hard error, not a silent fallback. The worker needs the `langfuse` package.

:::caution These are raw credentials, not secret names
This is the only provider that takes credentials inline rather than as a `*_secret_key`. A key
written into a wfspec passes through workflow context and history in plaintext — prefer
configuring the environment variables on the worker and omitting the fields entirely.
:::

Scoring and trace reading also rely on tracing: they use the run's `trace_id` as the Langfuse
trace id, which is correct when the deployment exports OpenTelemetry traces to Langfuse
(`MOCO_OTEL_ENABLE_LANGFUSE=true`).

## Defaults

| Activity | Timeout | Max attempts |
| --- | --- | --- |
| `langfuse.run_experiment` | 3600 s | **1** — an experiment must not be replayed |
| `langfuse.create_score` | 30 s | 3 — safe, thanks to the deterministic score id |
| `langfuse.get_trace` | 30 s | 3 — read-only |
| `langfuse.list_traces` | 30 s | 3 — read-only |

---

## `langfuse.run_experiment`

Runs every item of a Langfuse dataset through a **task workflow**, then scores each result with one
or more **evaluator workflows**, and records the run in Langfuse.

Each dataset item's `input` is handed to the task workflow as its input, unchanged — no
schema is imposed, so the dataset must be shaped to match the workflow's inputs. Each evaluator
receives `{input, output, expected_output, metadata}` and must return a dict, or a list of dicts,
carrying `name` and `value`; a missing `name` defaults to the evaluator's workflow name.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dataset_name` | str | yes | — | Langfuse dataset to run |
| `task` | [WorkflowSpecInfo](#workflowspecinfo) | yes | — | Workflow run for each dataset item |
| `evaluators` | list[[WorkflowSpecInfo](#workflowspecinfo)] | no | `[]` | Workflows that score each result |
| `experiment_name` | str | no | `null` | Experiment name in Langfuse |
| `run_name` | str | no | `null` | Name of this run |
| `description` | str | no | `null` | Run description |
| `metadata` | dict | no | `null` | Metadata attached to the run |
| `max_concurrency` | int | no | `null` | Dataset items processed in parallel |
| `public_key` | str | no | `LANGFUSE_PUBLIC_KEY` | Langfuse public key |
| `secret_key` | str | no | `LANGFUSE_SECRET_KEY` | Langfuse secret key |
| `base_url` | str | no | `LANGFUSE_BASE_URL` | Langfuse endpoint |

#### WorkflowSpecInfo

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `name` | str | no | `null` | Name of a deployed wfspec |
| `version` | str | no | latest | Version to run |
| `content` | str \| list[str] | no | `null` | The wfspec YAML inline — a complete document with `header` and `main` — instead of a deployed name |

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `name` | str \| null | Experiment name |
| `run_name` | str \| null | Run name |
| `description` | str \| null | Run description |
| `experiment_id` | str \| null | Langfuse experiment id |
| `dataset_run_id` | str \| null | Langfuse dataset run id |
| `dataset_run_url` | str \| null | Link to the run in the Langfuse UI |
| `item_results` | list[object] | One per dataset item: `{output, evaluations, trace_id, dataset_run_id}` |
| `run_evaluations` | list[object] | Run-level evaluations, each `{name, value, comment, data_type, metadata}` |

**Example**

Running a deployed task workflow against a dataset, with three deployed evaluators:

```yaml
- task_name: run-experiment
  activity:
    type: langfuse.run_experiment
    input:
      dataset_name: '{{ dataset_name }}'
      task:
        name: moco-agent/moco-agent-cli
      evaluators:
        - name: is_valid-wfspec
        - name: is_runnable-wfspec
        - name: llm-judge
  output:
    as: experiment_result
```

An evaluator is an ordinary workflow. It declares the four inputs it receives and returns its
score as the workflow `output`:

```yaml
header:
  schema_version: 2.0.0
  workflow_name: exact-match

input:
  input:
  output:
  expected_output:
  metadata:

output:
  name: exact_match
  value: '{{ 1.0 if output == expected_output else 0.0 }}'

main:
  set: []
```

:::caution Each dataset item starts a top-level workflow
On the Temporal runtime, every task and evaluator is launched as its own top-level workflow, not as
a child of the caller. A large dataset is therefore a large fan-out — set `max_concurrency` to bound
it, and size the worker fleet accordingly.
:::

---

## `langfuse.create_score`

Attaches one or more scores to the **currently running workflow's trace**. There are no trace,
observation or session fields: the target is always the caller's own trace.

Supply either the single-score shorthand (`name` / `value` / …) **or** a `scores` list — never both.

`data_type` must agree with the value: `CATEGORICAL` and `TEXT` need a string, `NUMERIC` and
`BOOLEAN` a number (booleans are stored as `1.0` / `0.0`). A mismatch is rejected at parse time.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scores` | list[[ScoreInput](#scoreinput)] | no | `null` | Several scores at once |
| `name` | str | no | `null` | Score name — single-score shorthand |
| `value` | number \| str \| bool | no | `null` | Score value — single-score shorthand |
| `data_type` | enum | no | `null` | `NUMERIC`, `CATEGORICAL`, `BOOLEAN` or `TEXT` |
| `comment` | str | no | `null` | Free-text rationale |
| `metadata` | dict | no | `null` | Extra metadata |
| `config_id` | str | no | `null` | Langfuse score config to validate against |
| `score_id` | str | no | `<trace_id>-<name>` | Explicit score id |
| `public_key` | str | no | `LANGFUSE_PUBLIC_KEY` | Langfuse public key |
| `secret_key` | str | no | `LANGFUSE_SECRET_KEY` | Langfuse secret key |
| `base_url` | str | no | `LANGFUSE_BASE_URL` | Langfuse endpoint |

#### ScoreInput

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `name` | str | yes | — | Score name |
| `value` | number \| str \| bool | yes | — | Score value |
| `data_type` | enum | no | `null` | `NUMERIC`, `CATEGORICAL`, `BOOLEAN` or `TEXT` |
| `comment` | str | no | `null` | Free-text rationale |
| `metadata` | dict | no | `null` | Extra metadata |
| `config_id` | str | no | `null` | Langfuse score config |
| `score_id` | str | no | `<trace_id>-<name>` | Explicit score id |

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `trace_id` | str | Trace the scores were attached to |
| `scores` | list[object] | The scores written, each `{score_id, name}` |

**Example**

Online scoring at the end of a run, skipped when there is no verdict to record:

```yaml
- task_name: record_scores
  skip_if: '{{ not verdict }}'
  activity:
    type: langfuse.create_score
    input:
      scores:
        - name: correctness
          value: "{{ float(verdict.get('correctness', 0.0)) }}"
          data_type: NUMERIC
          comment: "{{ verdict.get('rationale', '') }}"
        - name: tone
          value: "{{ verdict.get('tone', 'unknown') }}"
          data_type: CATEGORICAL
  output:
    as: score_result
```

:::note Retries upsert rather than duplicate
The score id defaults to `<trace_id>-<name>`, so a retry overwrites the previous score instead of
adding a second one. Override `score_id` only if you actually want several scores of the same name
on one trace.
:::

:::caution It needs a trace
`langfuse.create_score` fails when the run has no trace id. Scores also only land where they can be
found if the deployment exports traces to Langfuse.
:::

---

## `langfuse.get_trace`

Reads one trace back from Langfuse: the trace itself, its observations (spans, generations, …)
with their level and status message, its scores, latency and cost. The output is meant to be read
by an LLM, so it is compact and bounded in size. This is the building block for **self-diagnosis**:
an agent that gets an unexpected result can look up what actually happened in the run.

Moco tags every span with its context, so span names read `[workflow] <name>`,
`[activity] <type>`, `[state] <state>`. A failing step shows up as an observation with
`level: ERROR` and the error in `status_message`.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trace_id` | str | no | the current run's trace | Trace to read |
| `errors_only` | bool | no | `false` | Keep only `ERROR` / `WARNING` observations, plus their ancestors |
| `include_io` | bool | no | `true` | Include input / output / metadata of the trace and its observations |
| `max_value_chars` | int | no | `2000` | Truncate each input / output / metadata value longer than this (JSON-serialized) |
| `max_observations` | int | no | `200` | Return at most this many observations, earliest first |
| `public_key` | str | no | `LANGFUSE_PUBLIC_KEY` | Langfuse public key |
| `secret_key` | str | no | `LANGFUSE_SECRET_KEY` | Langfuse secret key |
| `base_url` | str | no | `LANGFUSE_BASE_URL` | Langfuse endpoint |

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `found` | bool | `false` if Langfuse has no such trace (yet); every other field is then empty |
| `trace_id` | str | The trace read |
| `name`, `timestamp`, `tags`, `user_id`, `session_id` | | Trace attributes |
| `latency` | number | Seconds |
| `total_cost` | number | USD |
| `html_path` | str | Path of the trace in the Langfuse UI |
| `input`, `output` | any | Trace input / output (truncated), when `include_io` |
| `scores` | list[object] | `{name, value, comment, observation_id}` |
| `error_count`, `warning_count` | int | Counted over **all** observations, before filtering |
| `observations` | list[object] | `{id, parent_observation_id, type, name, level, status_message, start_time, end_time, duration_ms, model, usage_details, input, output, metadata}`, sorted by start time |
| `truncated` | bool | `true` when `max_observations` cut the list |

Values longer than `max_value_chars` become a string ending in `…[truncated N chars]`.

**Example**

Look at what went wrong in a run whose trace id the caller passed in:

```yaml
- task_name: diagnose
  activity:
    type: langfuse.get_trace
    input:
      trace_id: '{{ failed_trace_id }}'
      errors_only: true
      max_value_chars: 500
  output:
    as: diagnosis
```

:::note A trace appears in Langfuse with a delay
Traces are exported in batches, so a run that just finished, and the run that is still executing,
are often not readable yet. Then the activity returns `found: false` rather than failing. Wait
and try again if you need it.
:::

---

## `langfuse.list_traces`

Lists trace summaries, newest first, to find a trace for `langfuse.get_trace`. Inputs and
outputs are not included.

Moco tags each trace with `wfspec_name:<workflow_name>` (plus `tier:<tier>` and
`activity_type:<type>` for the activities it ran), so filtering by tag finds a workflow's runs.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `tags` | list[str] | no | `null` | Only traces carrying **all** of these tags |
| `name` | str | no | `null` | Trace name |
| `user_id` | str | no | `null` | User id |
| `session_id` | str | no | `null` | Session id |
| `from_timestamp` / `to_timestamp` | datetime | no | `null` | Time range (ISO 8601) |
| `environment` | list[str] | no | `null` | Langfuse environments |
| `order_by` | str | no | `timestamp.desc` | `<field>.<asc\|desc>` |
| `limit` | int | no | `20` | Page size, 1–100 |
| `page` | int | no | `1` | Page number |
| `public_key` / `secret_key` / `base_url` | str | no | `LANGFUSE_*` | Credentials, as above |

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `traces` | list[object] | `{trace_id, name, timestamp, tags, latency, total_cost, session_id, user_id, html_path}` |
| `page`, `total_items`, `total_pages` | int | Pagination |

**Example**

Find the recent runs of a workflow, then read the newest one:

```yaml
- task_name: recent_runs
  activity:
    type: langfuse.list_traces
    input:
      tags: ['wfspec_name:my-workflow']
      limit: 5
  output:
    as: runs

- task_name: newest_run
  skip_if: '{{ not runs["traces"] }}'
  activity:
    type: langfuse.get_trace
    input:
      trace_id: '{{ runs["traces"][0]["trace_id"] }}'
      errors_only: true
  output:
    as: newest
```
