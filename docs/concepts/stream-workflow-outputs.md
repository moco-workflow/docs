---
sidebar_label: Stream Workflow Outputs
---

# Stream Workflow Outputs

A workflow's result arrives only when the run finishes. To show progress before that (a counter, a
partial answer, an agent's thinking), a workflow **streams** values to the client watching the run.

Streaming runs one way, from the workflow to the client, and is separate from the
[events used inside workflows](./events.md) (`emit_event`, `wait_for`, state machines). Those
coordinate execution: they are durable and can change what a workflow does. Stream events
coordinate nothing. They are best-effort output for a client to watch:

- **Always on.** Every run streams. You do not need `debug_mode`.
- **Not durable.** Stream events are not written to workflow history, and they are not replayed. A
  client that is not listening when an event is published never sees it.
- **Cheap.** A stream event costs no Temporal history, so emitting many is fine.
- **Readable with the trace id.** Anyone who has a run's `trace_id` and valid credentials can
  read its stream. **Never stream a secret.**

---

## How it works

```
 workflow (engine / activity)
   │  name#  or  builtin.event.emit_stream_event
   ▼
 stream bus (RabbitMQ), topic "<trace_id>:events"
   │
   ▼
 moco-server ──► SSE   GET /api/workflow/events/{trace_id}
             └─► MCP   progress notifications of execute_workflow (what `moco run` prints)
```

Every stream event goes through the activity `builtin.event.emit_stream_event`. That includes the
events a `#` variable produces and the progress events the engine and long-running activities
publish. The activity publishes on a RabbitMQ topic named after the run's `trace_id`. moco-server
subscribes to that topic and forwards each event to the client.

- **Keyed by `trace_id`.** Child workflows inherit their parent's `trace_id`, so a parent and all
  its children stream into one feed. Use `workflow_id` on each event to tell them apart.
- **Needs the stream bus.** Events flow only when `MOCO_RMQ_CONNECTION_URL` is set on both the
  server and the workers. Without it, runs still work but publish no stream events.

---

## The stream event

Each stream event has this shape:

```json
{
  "event_type": "progress",
  "workflow_id": "batch-import:1.0.0:alice:6f1c0f2a…",
  "event_data": { "key": "_progress", "value": "batch 3 of 10" },
  "timestamp": { "__python_type__": "datetime", "str_value": "2026-12-05T10:15:02.511+00:00" }
}
```

| Field | Description |
|-------|-------------|
| `event_type` | What kind of event this is. See the table below |
| `workflow_id` | The workflow (parent or child) that published the event |
| `event_data` | The payload. Its shape depends on `event_type` |
| `timestamp` | When the event was published. Values that JSON cannot represent come wrapped in a type hint, so a datetime arrives as `{"__python_type__": "datetime", "str_value": …}` |

| `event_type` | Published by | `event_data` |
|--------------|--------------|--------------|
| `workflow_progress` | the platform | Run lifecycle. `status` says which event it is: `workflow_start`, `workflow_end`, `workflow_error`, `step_start`, `step_end`, `step_error` or `activity_progress` |
| `debug_data` | a bare `name#` | `{key, value}` |
| any other string | `name#topic`, or `emit_stream_event` | `{key, value}` for `name#topic`; whatever you pass to `emit_stream_event` |

The server publishes `workflow_start`, then `workflow_end` or `workflow_error`, around a
**synchronous** run (`POST /api/workflow/execute`, or the MCP tool `execute_workflow`). These are
the events a client waits for to know the stream is finished. An `activity_progress` event comes
from a long-running activity reporting its own progress. Its `event_data` carries `stage`,
`activity_type`, `message` and `elapsed_sec`, plus `done`, `total` and `percent` when the activity
can count its work.

---

## Streaming from a wfspec

### With `#`

End a variable name with `#` wherever a value is written: the keys of `set`, `output.set`,
`context` and `input` maps, and the value of `output.as`. The engine stores the value as usual and
also streams it with `event_data: {key, value}`:

| Write | `event_type` |
|-------|--------------|
| `name#` | `debug_data` |
| `name#topic` | `topic` |
| `name#{{ expr }}` | the expression's value, worked out when the value is written |

A topic cannot be `workflow_progress`, which is reserved for lifecycle events.

```yaml
header:
  schema_version: 2.0.0
  workflow_name: batch-import

input:
  batches:

output:
  imported: "{{ imported }}"

main:
  tasks:
    - task_name: init
      set:
        - imported: 0

    - task_name: import-batches
      loop:
        in: "{{ batches }}"
        foreach: batch
        index: i
        do:
          tasks:
            - task_name: load-batch
              activity:
                type: http.request
                input:
                  method: POST
                  url: https://ingest.example.com/batches
                  json_data: "{{ batch }}"
                  output_json: true
              output:
                as: _loaded
            - task_name: report
              set:
                # event_type "progress": a status line for the client
                - _progress#progress: "batch {{ i + 1 }} of {{ len(batches) }}"
                # bare `#` is event_type "debug_data": the stored value is streamed too
                - imported#: "{{ imported + len(batch) }}"
```

A leading `_` keeps a variable task-local, so `_progress` exists only to be streamed. To combine
`#` with the other variable markers, see
[Streaming values with `#`](./expressions.md#streaming-values-with-).

### With `builtin.event.emit_stream_event`

Call the activity yourself when the payload is not a variable you are storing, or when you want
to choose the shape of `event_data`:

```yaml
- task_name: report-progress
  activity:
    type: builtin.event.emit_stream_event
    input:
      event_type: progress
      workflow_id: '{{ __sys_info__["workflow_id"] }}'
      event_data:
        message: "Processed {{ done }} of {{ total }} records"
        done: "{{ done }}"
        total: "{{ total }}"
```

The activity runs locally and is never retried. If the stream bus is not configured, it does
nothing. See the [activity reference](../reference/activities/event.md#builtineventemit_stream_event).

---

## Consuming the stream from a client

### Server-Sent Events (REST)

`GET /api/workflow/events/{trace_id}` streams one run's events as
[Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html). The stream is
keyed on the `trace_id`, not on the request that runs the workflow, so the order matters:

1. **Create a trace id** (32 lowercase hex characters, e.g. a UUID4 without dashes).
2. **Open the stream.** Events published before you subscribe are lost: nothing is replayed.
3. **Start the run** with `POST /api/workflow/execute` or `/start`, passing the same id in
   `options.trace_id`.

Because the stream does not depend on the run request, it works for `/start` too, and it keeps
streaming after the execute POST hits a proxy timeout. A client can also reconnect after a page
reload, but it misses whatever was published while it was disconnected.

The server sends these frames:

| `event:` | `data:` | Meaning |
|----------|---------|---------|
| `ready` | `{"trace_id": …}` | Subscribed. Safe to start the run now |
| `stream` | a stream event | One event from the run |
| `dropped` | `{"count": n}` | The client fell behind and `n` events were dropped (the server queues at most 1000) |
| `error` | `{"message": …}` | The server has no stream bus configured. The stream then closes |

A comment line (`: keepalive`) is sent after 15 seconds of silence. The server closes the stream
after the `workflow_end` or `workflow_error` event. A run started with `/start` gets no such
bookend, so the client must close the stream itself, for example when polling
`/api/workflow/status` reports the run finished.

**curl:**

```bash
TRACE_ID=$(uuidgen | tr -d '-' | tr 'A-F' 'a-f')

# terminal 1: follow the stream
curl -N -H "Authorization: ApiKey $MOCO_API_KEY" \
  "https://www.my-moco.com/api/workflow/events/$TRACE_ID"

# terminal 2: run the workflow under that trace id
curl -X POST https://www.my-moco.com/api/workflow/execute \
  -H "Authorization: ApiKey $MOCO_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"wfspec_info\": {\"name\": \"batch-import\"},
       \"input_data\": {\"batches\": [[1, 2], [3]]},
       \"options\": {\"trace_id\": \"$TRACE_ID\"}}"
```

```
event: ready
data: {"trace_id": "9b2e…"}

event: stream
data: {"event_type": "workflow_progress", "workflow_id": "batch-import:…", "event_data": {"status": "workflow_start"}, "timestamp": {…}}

event: stream
data: {"event_type": "progress", "workflow_id": "batch-import:…", "event_data": {"key": "_progress", "value": "batch 1 of 2"}, "timestamp": {…}}
…
event: stream
data: {"event_type": "workflow_progress", "workflow_id": "batch-import:…", "event_data": {"status": "workflow_end"}, "timestamp": {…}}
```

**TypeScript (browser or Node 18+):** the endpoint requires an `Authorization` header, which the
browser's `EventSource` cannot send. Read the response with `fetch` and parse the frames yourself:

```ts
interface StreamEvent {
  event_type: string;            // 'workflow_progress' | 'debug_data' | your topic
  workflow_id?: string;
  event_data?: any;
  timestamp?: string | { __python_type__: string; str_value: string };
}

async function followRun(
  baseUrl: string,
  apiKey: string,
  traceId: string,
  onEvent: (e: StreamEvent) => void,
  signal?: AbortSignal,
): Promise<void> {
  const res = await fetch(`${baseUrl}/api/workflow/events/${traceId}`, {
    headers: { Accept: 'text/event-stream', Authorization: `ApiKey ${apiKey}` },
    signal,
  });
  if (!res.ok || !res.body) throw new Error(`event stream: HTTP ${res.status}`);

  const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
  let buffer = '';
  for (;;) {
    const { done, value } = await reader.read();
    if (done) return;                       // server closed it after workflow_end/_error
    buffer += value;
    const frames = buffer.split('\n\n');
    buffer = frames.pop() ?? '';            // a frame may straddle two chunks
    for (const frame of frames) {
      let name = 'message';
      let data = '';
      for (const line of frame.split('\n')) {
        if (line.startsWith('event:')) name = line.slice(6).trim();
        else if (line.startsWith('data:')) data += line.slice(5).trim();
      }
      if (!data) continue;                  // keepalive comment
      const payload = JSON.parse(data);
      if (name === 'stream') onEvent(payload);
      else if (name === 'error') throw new Error(payload.message);
      else if (name === 'dropped') console.warn(`${payload.count} events dropped`);
    }
  }
}

// usage: subscribe first, then start the run under the same trace id
const traceId = crypto.randomUUID().replace(/-/g, '');
const following = followRun(BASE_URL, API_KEY, traceId, (e) => {
  if (e.event_type === 'progress') console.log(e.event_data.value);
});
const result = await fetch(`${BASE_URL}/api/workflow/execute`, {
  method: 'POST',
  headers: { Authorization: `ApiKey ${API_KEY}`, 'Content-Type': 'application/json' },
  body: JSON.stringify({
    wfspec_info: { name: 'batch-import' },
    input_data: { batches: [[1, 2], [3]] },
    options: { trace_id: traceId },
  }),
}).then((r) => r.json());
await following;
```

To make sure no event is missed, wait for the `ready` frame before you start the run.

### MCP

The MCP tool `execute_workflow` streams on its own. While the workflow runs, the server sends an
MCP **progress notification** for each stream event, and the notification's `message` is the event
as JSON. The `progress` / `total` numbers are synthetic: they only grow, and the last notification
(sent for `workflow_end` or `workflow_error`) sets `progress` equal to `total`. This is how
`moco run` prints a run's output live. `execute_workflow` is the only MCP tool that streams.

**Python** ([`mcp` SDK](https://github.com/modelcontextprotocol/python-sdk)):

```python
import asyncio
import json

from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client


async def main() -> None:
    headers = {"Authorization": f"Bearer {API_KEY}"}
    async with streamablehttp_client("https://www.my-moco.com/mcp", headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            async def on_progress(progress: float, total: float | None, message: str | None) -> None:
                if not message:
                    return
                event = json.loads(message)
                if event["event_type"] == "progress":
                    print(event["event_data"]["value"])

            result = await session.call_tool(
                "execute_workflow",
                {
                    "wfspec_info": {"name": "batch-import"},
                    "input_data": {"batches": [[1, 2], [3]]},
                },
                progress_callback=on_progress,
            )
            print(result.content[0].text)  # {"success": true, "result": {...}}


asyncio.run(main())
```

**TypeScript** ([`@modelcontextprotocol/sdk`](https://github.com/modelcontextprotocol/typescript-sdk)):

```ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';
import { CallToolResultSchema } from '@modelcontextprotocol/sdk/types.js';

const client = new Client({ name: 'my-app', version: '1.0.0' });
await client.connect(
  new StreamableHTTPClientTransport(new URL('https://www.my-moco.com/mcp'), {
    requestInit: { headers: { Authorization: `Bearer ${API_KEY}` } },
  }),
);

const result = await client.callTool(
  {
    name: 'execute_workflow',
    arguments: { wfspec_info: { name: 'batch-import' }, input_data: { batches: [[1, 2], [3]] } },
  },
  CallToolResultSchema,
  {
    onprogress: ({ message }) => {
      if (!message) return;
      const event = JSON.parse(message);
      if (event.event_type === 'progress') console.log(event.event_data.value);
    },
    resetTimeoutOnProgress: true,  // a long run keeps the request alive while it streams
  },
);
```

---

## Limits

- **Best effort.** A failed publish is logged and does not fail the run, and a slow client loses
  events (reported in a `dropped` frame) rather than slowing the run down.
- **No replay.** Subscribe before the run starts. A run's past stream events cannot be fetched
  later. For a durable record use the run's result, `builtin.state.*`, or
  `/api/workflow/history`.
- **Output only.** A client cannot send anything back through the stream, and workflows cannot
  subscribe to it. To deliver data *into* a workflow, use
  [events in workflows](./events.md).

---

## Next Steps

- [Events in Workflows](./events.md): coordinating workflows with `emit_event` and `wait_for`
- [Expressions](./expressions.md#streaming-values-with-): the `#` marker together with the other markers
- [Event Activities](../reference/activities/event.md): the `emit_stream_event` reference
- [Run a Workflow through the API](../guides/run-moco-workflow-through-api.md): REST and MCP in full
