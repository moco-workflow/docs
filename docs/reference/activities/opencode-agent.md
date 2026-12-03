---
sidebar_label: OpenCode Agent
---

# OpenCode Agent Activities

One activity, `opencode_agent.query`, runs a full [opencode](https://opencode.ai) (v2) coding-agent
loop inside a single activity and returns the agent's final result. Unlike
[`claude_agent.query`](./claude-agent.md), it works with any model provider opencode supports:
Anthropic, OpenAI, OpenRouter, a local Ollama, and others.

Use it for open-ended tasks you cannot specify step by step. For a single prompt and response, use
[`openai.chat.completions`](./openai.md) instead: an agent loop is slower and more expensive.

## Setup

Choose a provider and model with `provider` and `model`. The provider API key is passed by name,
not inline: `apikey_secret_key` names a secret holding it. A bare `NAME` resolves a user-scoped
secret, `global/NAME` a global one. Omit it only for providers that need no key, such as a local
`ollama`. Use `base_url` to route the provider through a gateway or reach a remote Ollama
(include `/v1`).

Deployment-enforced ceilings clamp what a workflow may ask for, and supply the value when the
workflow omits it:

| Variable | Purpose |
| --- | --- |
| `MOCO_OPENCODE_AGENT_MAX_TURNS` | Ceiling for `max_turns` |
| `MOCO_OPENCODE_AGENT_MAX_TOOL_CALLS` | Ceiling for `max_tool_calls` |
| `MOCO_OPENCODE_AGENT_WORK_DIR` | Root of each run's private workspace |
| `MOCO_OPENCODE_AGENT_SKILL_ROOT` | `:`-separated search path of directories holding installed skills |
| `MOCO_OPENCODE_AGENT_BINARY` | Path to the opencode v2 binary (default `opencode`) |
| `MOCO_OPENCODE_AGENT_STARTUP_TIMEOUT_SEC` | How long a run's opencode server may take to start (default 30) |

:::note This activity runs on the opencode agent worker
`opencode_agent.query` is served by the `opencode_agent` worker type (task queue `opencode_agent`),
not the base worker, which keeps the opencode binary out of the base image. Workflows still run on
the base worker and route the activity across automatically; nothing in the wfspec changes.
Because it is remote-queued, `execute_locally` has no effect.
:::

## Defaults

86400 s (1 day) timeout, **1 attempt**, heartbeating every 20 s against a 60 s timeout.

An agent run has side effects (tool calls, real spend), so it is never retried. As a result, a
missed heartbeat is a permanent failure.

To bound a run, set `timeout_sec` in the activity's `input`, not
`options.retry_policy.timeout_sec`. The input timeout interrupts the agent and returns a
**partial result**; exhausting the activity timeout just fails the activity. `max_turns` and
`max_tool_calls` behave the same way.

---

## `opencode_agent.query`

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `prompt` | str | yes | — | The task for the agent |
| `provider` | str | yes | — | opencode provider ID: `anthropic`, `openai`, `openrouter`, `ollama`, … |
| `model` | str | yes | — | Model ID within the provider |
| `apikey_secret_key` | str | no | `null` | Secret name holding the provider API key |
| `base_url` | str | no | `null` | Provider endpoint override |
| `agent` | str | no | `"build"` | opencode primary agent (`build`, `plan`). Its own rules are always narrowed by the grant |
| `system_prompt` | str | no | `null` | Extra instructions, added to opencode's own |
| `capabilities` | [OpencodeCapabilities](#capabilities) | no | empty | What the agent may do. Empty means text only |
| `max_turns` | int | no | deployment ceiling | Maximum agent steps (model round-trips) |
| `max_tool_calls` | int | no | deployment ceiling | Maximum tool calls |
| `timeout_sec` | number | no | `null` | Wall-clock limit; interrupts the agent and returns a partial result |
| `workspace_subdir` | str | no | `null` | Name of a subdirectory inside the run's private workspace. Must be a plain name, not a path |
| `env` | dict[str, str] | no | `{}` | Extra environment variables for the agent's shell commands. Names that could redirect a provider or inject code (`OPENCODE_*`, `*_API_KEY`, `XDG_*`, `PATH`, `LD_PRELOAD`, …) are rejected |
| `relay_topic` | str | no | `"default"` | Event topic progress is relayed on |
| `relay_event_type` | str | no | `null` | `event_type` stamped on relayed events |
| `relay_granularity` | enum | no | `"result"` | `none`, `result`, `turn` or `message` |
| `relay_thinking` | bool | no | `false` | Include reasoning text in relayed events |
| `target_workflow_id` | str | no | current workflow | Workflow relayed events are delivered to |
| `debug_thinking` | bool | no | `false` | Include reasoning text in the debug stream |
| `debug_tool_input` | bool | no | `false` | Include tool argument *values* in the debug stream |
| `include_transcript` | bool | no | `false` | Return a compact transcript (text, tool calls, steps) |
| `max_result_chars` | int | no | `null` | Truncate the returned result text |
| `max_transcript_chars` | int | no | `null` | Truncate the returned transcript |

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `result` | str | The agent's final answer |
| `is_error` | bool | Whether the run failed, was interrupted, or timed out |
| `terminal_reason` | str \| null | `failed`, `timeout`, `max_turns`, `max_tool_calls`, or opencode's interrupt reason |
| `error` | str \| null | opencode's error message for a failed run |
| `num_turns` | int | Agent steps taken |
| `duration_ms` | int \| null | Run duration |
| `total_cost_usd` | number \| null | Cost reported by opencode (0 for providers it has no pricing for) |
| `usage` | dict \| null | Token usage |
| `tool_calls` | list[object] | Tools invoked, each `{name, is_error}` |
| `denied_tools` | list[str] | Actions the agent attempted that the permission gate refused |
| `timed_out` | bool | Whether `timeout_sec` stopped the run |
| `truncated` | bool | Whether `result` or `transcript` was cut to fit its cap |
| `session_id` | str \| null | opencode session ID, informational only |
| `transcript` | list[object] \| null | Compact transcript, when `include_transcript` is set |

**Example**

```yaml
- task_name: summarize
  activity:
    type: opencode_agent.query
    input:
      provider: anthropic
      model: claude-sonnet-5-5
      apikey_secret_key: global/ANTHROPIC_API_KEY
      prompt: Fetch https://example.com and summarize it in one sentence.
      capabilities:
        builtin_tools: [webfetch]
      max_turns: 4
      timeout_sec: 300
  output:
    set:
      - summary: '{{ _["result"] }}'
      - failed: '{{ _["is_error"] }}'

- task_name: check
  raise:
    if: '{{ failed }}'
    type: error
    error_type: AgentError
    message: 'agent failed: {{ summary }}'
```

A runnable example lives in `moco-examples/activities/opencode-agent-query.yaml`.

---

## Capabilities

:::warning Deny by default
The agent starts with **no capabilities**, and every tool must be granted explicitly. The agent
reads content you do not control (web pages, files, tool output) and then acts on it, so grant
the smallest set of tools the task needs.
:::

| Field | Type | Purpose |
| --- | --- | --- |
| `builtin_tools` | list[str] | opencode actions: `read`, `glob`, `grep`, `webfetch`, `websearch`, and the elevated `edit` and `shell` |
| `mcp_servers` | dict[str, object] | External MCP servers, keyed by name |
| `mcp_tools` | list[str] | Tool names allowed from those servers, as opencode names them: `<server>_<tool>`. A trailing `*` is supported (`"github_*"`) |
| `skills` | list[str] | Skills from this deployment's skill catalog, by name |

**Never grantable:** `subagent`, because an opencode subagent runs under its own permission rules
rather than a subset of its parent's, so it would escape the grant. Also `question` (there is no
human to answer it), `external_directory` (the workspace is the boundary) and `execute`.

**External MCP servers** must be remote: `{"type": "remote", "url": "https://..."}`. Local
(process-spawning) servers are rejected. Supply credentials with `headers_secret_key`, naming a
secret that holds a JSON object of headers, rather than inline `headers`.

**Skills** are installed on the worker by the operator (the image ships moco-devkit's skills) and
selected by name. A workflow can never supply a path.

### Elevated capabilities

Granting `edit` or `shell` escalates the authorization check from `run_agent` to
`run_agent_elevated` against `internal.opencode_agent_activities`. `shell` runs commands as the
worker user. The run's shell environment does not contain the provider key, but a shell can still
reach the opencode server process that holds it, so treat a `shell` grant as handing over that
key.

As with every internal resource, the check **fails open** when no policy is deployed: a deployment
that wants the activity restricted must deploy a policy for `internal.opencode_agent_activities`.

## Runs are isolated

Every run gets its own private opencode server and working directory, both deleted when the run
ends. Nothing persists between runs, no configuration on the worker can widen a run's
permissions, and sessions cannot be resumed. To build a multi-turn conversation, loop in the workflow and pass the
earlier context back through `prompt`.
