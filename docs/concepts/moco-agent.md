---
sidebar_label: Moco Agent
---

# Moco Agent

The moco platform can already *do* a lot. Activities reach the outside world, workflows combine
them into reliable procedures, schedules run them on their own, and events and state tie them
together. What it lacks is something that decides **what to do**: something that understands a
request in plain language, picks the right workflow, calls it, remembers what happened and asks a
person before doing anything risky.

**Moco Agent** adds that brain. It is an agent harness built **entirely from moco workflows**.
Its memory, routing, agent loop, tools, approvals and guardrails are all workflows deployed on the
same platform they control. The platform is the body and the harness is the mind. Because both are
made of the same material, the agent can use the platform's abilities, and it can also grow
them: it can build, test and publish new workflows, which turns moco into a
**self-evolving platform**.

---

## Body and mind

Every faculty an agent needs maps onto something the platform already has:

| Agent faculty | Platform piece |
|---------------|----------------|
| Primitive abilities | [Activities](./activities.md): HTTP, SQL, Kubernetes, LLMs, MCP, … |
| Skills | Deployed workflows that declare themselves as tools (`header.metadata.tool`) |
| Habits | Schedules: a workflow run on a cron or interval |
| Learning a skill | Publishing a workflow package |
| Trying a skill on a few people, then everyone | Releasing a package to targets, then widening them |
| Forgetting a bad skill | Rolling back or undeploying a release |
| Authority | The deploy and access privileges of the user the agent acts for |

The harness supplies what the platform does not have: understanding, memory, judgement and the
agent loop.

---

## What the harness provides

Each of these is a moco workflow, so it gets durable execution, retries and `moco test` for free:

- **Models.** A chat model for writing answers, and a [TypeSafe System One](../reference/activities/typesafe.md)
  classifier for cheap typed decisions: routing, screening content and choosing what to remember.
  The classifier never writes text. It only answers yes/no, pick-one and score questions.
- **Prompts.** Versioned prompt templates and question sets, deployed like any other workflow.
- **Memory.** Short-term memory (the conversation and a rolling summary) and long-term memory
  (facts, preferences, lessons and episodes that carry across sessions). Learned memory never
  reaches other users without a person approving it.
- **Knowledge.** Retrieval over indexed documents (pgvector). Unlike memory, knowledge is
  authoritative and can be cited.
- **Routing and profiles.** A request is routed to a **profile**, one way of handling it:
  `chat` (a plain answer), `rag` (an answer grounded in knowledge), `react` (a tool-using loop),
  `memory`, or a custom one. An agent can also run a coding agent, such as Claude, as a profile.
- **Tools** and **human-in-the-loop approval** (see [below](#tools-how-the-brain-reaches-the-body)).
- **Background jobs.** Work that takes longer than a chat turn runs as a job and reports back
  into the conversation.
- **Guardrails, telemetry and feedback.** Content and tool-call checks, cost limits, usage
  counters and 👍/👎 feedback.
- **Durable sessions.** A conversation is a long-running [entity workflow](./how-to-run-workflow.md#entity-workflows).
  You can come back to it after any idle period, and its context stays bounded.

A web UI provides chat and administration for any agent: settings, tools, memory, approvals,
jobs and health. On a local moco-dev-server it is served at `/apps/moco-agent`.

---

## An agent is a definition

The harness is deployed once. An **agent** is a declarative **agent definition**: a small data
workflow named `agent.<agent_id>` that says what this agent is. In the common case a new agent
needs no logic workflows of its own:

```yaml
header:
  schema_version: 2.0.0
  workflow_name: agent.ops-assistant

context:
  definition:
    agent_id: ops-assistant
    display_name: Ops Assistant
    harness: ">=0.3 <3.0"                 # harness versions this agent works with
    persona_prompt: persona.ops           # a deployed prompt
    models:
      inference:
        provider: default
        apikey_secret_key: MY_LLM_TOKEN   # a secret *name*, never a value
    router:
      default_profile: chat
      classifier: true
      slash: {/tools: react, /chat: chat}
    profiles: [chat, react]
    toolsets: [k8s-readonly]
    guard: {checks: [screen_content, check_tool_call]}
    hitl: {approval_timeout_sec: 86400}   # how long an approval request stays open

output:
  definition: "{{ definition }}"

main:
  task_name: emit-definition
  set:
    - _loaded: true
```

| Term | Meaning |
|------|---------|
| **Agent definition** | The `agent.<agent_id>` workflow above: persona, models, router, profiles, toolsets, knowledge, memory policy, guards, limits and access |
| **Profile** | One way of handling a request: a configuration of the harness's agent loop, or a custom workflow |
| **Toolset** | A named group of tools. Agents and profiles reference toolsets, not single tools |
| **Session** | One conversation between one user and one agent |
| **Turn** | One user message in, one answer out |

Two reference agents ship with the harness. `moco-assistant` uses every part of it: chat, RAG over
the moco docs, tools, memory, a Claude profile and an async workflow builder. `ops-assistant` is
the minimal case: chat plus a tool loop over read-only Kubernetes tools, with no logic workflows
at all.

Agent settings have tiers. A definition sets the defaults, an admin can change the agent's
settings at runtime (in the UI, without republishing), and each user can set their own preferences
on top. An extension or a lower tier can tighten policy but never loosen it.

---

## Tools: how the brain reaches the body

The model never calls an activity directly. Every action goes through a **tool**, and tools are
grouped into toolsets an admin enables per agent:

| Tool source | What it offers |
|-------------|----------------|
| Built-in | Knowledge search, memory recall and remember, ask the user, current time, … |
| Workflow providers | Your deployed workflows that declare `header.metadata.tool`. See [Exposing a Workflow as an Agent Tool](../guides/workflow-as-agent-tool.md) |
| Activity providers | Moco activities an admin imports, such as `http.request` or `sql.query` |
| MCP providers | Tools imported from an MCP server and kept in sync |
| `moco-platform` | The whole platform: search, describe and run any activity the agent's access tier allows, and any workflow shared to all, with no import step |

Every tool states its `side_effects` (`none`, `read`, `write` or `external`) and has a
permission:

- **`auto`**: the agent may call it freely. This is the default for `none` and `read` tools.
- **`approve`**: each call waits for a person to approve it, with the exact arguments shown. This
  is the default for `write` and `external` tools.
- **`deny`**: never offered.

**Tools run as the calling user.** A tool workflow runs with the identity of the person chatting
(or, for a scheduled run, the admin who installed the schedule). The platform's own access control
then applies. The agent can never read, run or publish anything that person could not, and there
is no all-powerful service account behind it.

---

## A self-evolving platform

The operations that change what the platform can do (validate a workflow, test it, publish it,
release it, roll it back) are **themselves moco workflows**. So self-evolution is not a separate
subsystem. It is ordinary agent behaviour with one more toolset, `moco-evolve`, which an admin
enables for an agent. An agent with that toolset can extend the platform it runs on, its own
harness included, and keep doing so in response to what it learns.

### The capability lifecycle

A new capability goes through the same steps a human developer would take, and each step is a
tool call that is permissioned, audited and, when set to `approve`, signed off by a person:

```
 build ─► validate ─► test ─► publish (private)
   ─► release to a canary (the requester, or an eval user) ─► evaluate
   ─► widen the audience ─► register as a tool ─► probation
                                                     │
        failing or a regression ─► roll back ─► repair ─► rebuild
        unused for a long time ─► undeploy
```

What tells the agent *what* to improve comes from the harness's telemetry: usage and quality
counters, 👍/👎 feedback with reasons, failing tools, and evaluation runs over answer sets.

### Evolution levels

| Level | What changes | Who does it |
|-------|--------------|-------------|
| **L0** | The agent's own settings | The agent, through tools |
| **L1** | Workflows: new tools, composite workflows, schedules, prompts, knowledge | The agent, through tools |
| **L2** | The harness's own workflow packages | The agent, behind stronger gates. A protected core always needs approval |
| **L3** | Activities, workers, engine code | People. The agent files a plain-language **capability request** (the problem, user stories, a proposed activity contract, evidence) for an admin |

L3 is the boundary. The agent can rewrite the workflows it is made of, but not the code those
workflows run on.

### Staying in control

- **Opt-in per agent.** Nothing evolves unless an admin enables the `moco-evolve` toolset for an
  agent.
- **Autonomy is a setting.** Each evolve tool is `auto` or `approve`. A cautious admin leaves
  publishing and releasing on `approve`, so a person approves each call. An approval is bound to
  the exact arguments, so the artifact that was approved is the artifact that gets published.
  Rolling back is `auto`, because it only takes away.
- **Authority is borrowed, never granted.** Evolve tools run as the caller, and the platform
  checks the caller's publish and deploy privileges on every call. Enabling the toolset delegates
  an admin's own deploy right to the agent. It cannot exceed it.
- **Private first.** An agent publishes privately and releases to a canary before anyone else
  sees the change. Rollback re-targets the previous version.
- **Provenance.** Each package an agent publishes records which agent and user built it, so its
  builds can be listed, reviewed and retired.

:::info Status (December 2026)
**Available as tools today:** validate, test, publish (private), release and roll back
(`moco-evolve`), the `moco-platform` toolset, and evaluation runs with feedback counters.

**In progress:** the agent building workflows itself, registering its builds as tools, automatic
probation and rollback, and a sandbox policy that limits which activities agent-built packages
may call.
:::

---

## Next Steps

- [Exposing a Workflow as an Agent Tool](../guides/workflow-as-agent-tool.md): give the agent new skills
- [Releasing and Sharing](./release-and-sharing.md): packages, stages, targets and access control, which the agent's evolve tools rely on
- [How Workflows Run](./how-to-run-workflow.md#entity-workflows): entity workflows, the model behind agent sessions
- [State Machines](./state-machines.md): the event-driven model behind sessions, approvals and the agent loop
- [Stream Workflow Outputs](./stream-workflow-outputs.md): how agent progress reaches the UI
