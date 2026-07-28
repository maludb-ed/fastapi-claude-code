# fastapi-claude-code — Framework Planning

## What this is

A Python FastAPI service that wraps the **Claude Agent SDK** (`claude-agent-sdk`) and exposes
the full functionality of Claude Code through HTTP API endpoints. It is explicitly a
**framework, not an application**: specific agent products are built *on top of it* by
configuration and extension, not by modifying the core.

It is also, by design, a **memory-first, ask-me-anything application** on the SaaS Plus+
two-memory architecture: everything the framework and its agents do is remembered —
current truth in **PostgreSQL 17** (record memory), the full history of what happened in
**MaluDB** (activity memory) — and the framework can answer natural-language questions
from both, including questions about the codebases its agents are building.

The one-sentence contract:

> "POST a task, get back an agent run — with the agent's identity, tool surface, permissions,
> workspace, and integrations all defined by a named profile — and every run remembered,
> so you can later ask the system anything about what was done and why."

## The two memories (SaaS Plus+ / MaluDB architecture)

```
                        ┌─────────────────────────────────┐
   API clients ───────► │  fastapi-claude-code            │
                        │  (FastAPI + Claude Agent SDK)   │
                        └────────┬───────────────┬────────┘
                          writes │               │ emits (every run, every tool use)
                                 ▼               ▼
                        PostgreSQL 17        structured log stream
                        (record memory:         │ ingestion job
                         sessions, runs,        ▼
                         profiles, usage)     MaluDB
                                 ▲           (activity memory)
                                 │               ▲
                          MCP server        MCP server
                                 ▲               ▲
                                 │               │
                        ┌────────┴───────────────┴────────┐
                        │  built-in AMA agent profile     │
                        │  POST /v1/ask — NL in, answer out│
                        └─────────────────────────────────┘
```

- **Record memory — PostgreSQL 17.** The current truth of the framework's domain:
  sessions, runs, profiles, workspaces, usage, approvals. Edited in place. Answers *data*
  questions ("what did profile `code-reviewer` cost this month?") via an agent reading
  Postgres through an MCP server.
- **Activity memory — MaluDB.** The append-only history of what every actor — human
  callers *and* the agents themselves — did: every session created, every prompt sent,
  every tool use (file read, file edited, command run, commit made), every result. Answers
  *activity* questions ("when did we start building the auth module?", "what did the agent
  change in `sessions.py` yesterday, and who asked for it?"). No screen is built for these;
  the log stream **is** the feature.

The dual role of activity memory here is the payoff: because the agents' tool uses are what
*builds the codebase*, the MaluDB trail is simultaneously an audit log of the framework and
a **development history of every project built with it**. "Ask me anything about the
codebase we're building" falls out of the logging discipline for free.

### Vibe coding as data generation (the thesis)

Vibe coding is normally ephemeral — a conversation happens, code appears, and the *process*
evaporates. This framework inverts that: **every vibe-coding session generates data.** The
prompts, the decisions, the tool uses, the diffs, the dead ends, the costs, the outcomes —
all of it lands as structured rows in PostgreSQL 17 (what is true now) and as an append-only
trail in MaluDB (what happened, when, by whom). The codebase is one output of a session;
the *dataset describing how the codebase came to be* is the other, equally deliberate
output. That dataset is what makes the system ask-me-anything: the conversation that built
the software becomes queryable knowledge about the software.

Consequently this is a **database-driven application** end to end: not just the run history
but the framework's own configuration — profiles, policies — are rows in PostgreSQL 17,
created and edited through the API. Files (YAML) exist only as seed/import format.

### Logging is not optional (and cannot be backfilled)

Every framework action and every agent event logs, from day one, at minimum:

| Field | In this framework |
|---|---|
| **when** | timestamp |
| **who** | actor — API key / tenant, or `agent:<profile>` / `subagent:<name>` for agent-initiated actions |
| **what** | action — `session.created`, `run.started`, `tool.bash`, `tool.edit`, `run.completed`, … |
| **where** | route / session id / workspace path |
| **which** | affected record ids — run id, file paths touched, SDK session id |
| **before/after** | for record changes and file edits (diffs where available from tool events) |

The normalized event schema (below) doubles as the log schema — one stream, two consumers:
the API's event-history endpoint and the MaluDB ingestion job. Transport: append to a
`log_events` table in PostgreSQL (durable, transactional with the run) → continuous
ingestion job ships into MaluDB.

## The AMA lens: actors, questions, memories

**Who asks?**
1. **Developers/operators** using the framework to build things.
2. **Downstream applications** built on the framework (programmatic callers).
3. **The agents themselves** (they may consult memory mid-task: "have we solved this before?").
4. **Admins** (cost, quota, health).

**What do they ask?** (starter inventory — grow this list; it drives the model)

| Question | Memory | Answered by |
|---|---|---|
| "What sessions are active? What did run X produce?" | Record | screens/API + Postgres MCP |
| "How much has profile Y cost this week?" | Record | Postgres MCP |
| "When did we start building the auth module?" | Activity | MaluDB MCP |
| "What files did the agent change yesterday, and why?" | Activity | MaluDB MCP |
| "Which prompt led to the change in `runner.py`?" | Activity | MaluDB MCP |
| "Has an agent ever run `alembic downgrade`? When?" | Activity | MaluDB MCP |
| "What approaches did we try for streaming before settling on SSE?" | Activity | MaluDB MCP |
| "Which tools does profile Z allow?" | Record | Postgres MCP |

Run the loop both ways: a question the memories can't answer is a gap in the model or the
logging; an entity nothing asks about is scope to cut.

**The AMA surface:** a built-in endpoint and agent profile —

```
POST /v1/ask   {question: "...", scope?: session|project|all}
```

— which runs a read-only agent profile (`ama`) equipped with two MCP servers: one over
PostgreSQL (record questions) and one over MaluDB (activity questions). The agent routes
the question to the right memory, or joins both ("show me the cost of the runs that built
the auth module"). This endpoint is itself just another agent run through the framework —
dogfooding the profile system.

## Framework choice: why the Claude Agent SDK (decided 2026-07-28)

Alternatives considered: **LangGraph/LangChain** and **pure code** (Anthropic API + tool
runner + our own tools).

The deciding observation: for a coding agent, the hard part is the *harness* — reliable
edit/bash/search tools, the prompts that drive them, permission enforcement, context
management, subagents — not the orchestration loop. The Agent SDK is Anthropic's
production-tuned Claude Code harness as a library; the project's contract ("Claude Code
functionality through API endpoints") is that harness.

- **LangGraph/LangChain** — strong at general workflow orchestration (state machines,
  model-agnostic, Postgres checkpointing) but ships no coding-agent capability; we would
  rebuild the harness inside its nodes at lower quality, plus an abstraction tax. Revisit
  only if requirements shift toward heterogeneous-model business workflows.
- **Pure code** — full in-process control (state straight to Postgres, no subprocess, no
  JSONL) but we would own harness parity with Claude Code forever. Defensible only if the
  harness itself were the product.

**Accepted SDK downsides:** Claude-only models; fast-moving package (message shapes change);
~1 GiB subprocess per run; internals steerable (options/hooks/MCP) but not modifiable.

**Insurance:** the `runner.py` + event-schema boundary. No code outside `agent/` touches
SDK types; Postgres/MaluDB, not the SDK, are the source of truth. An engine swap would be
confined to `runner.py` + `options.py`.

**Re-evaluation tripwires:** (1) requirement for non-Claude models; (2) subprocess resource
cost dominating at scale; (3) context-management control that hooks/MCP can't reach.

### Capacity planning (target: Ubuntu 24.04, one instance per client)

- ~1 GiB/run is a worst-case provisioning figure, not constant usage: ~150–300 MB Node
  runtime baseline + session working state (transcript, tool outputs) that grows with the
  run. Mode A means **idle sessions cost zero RAM** — memory scales with concurrent runs
  only.
- Sizing rule: `RAM ≈ 2 GB (OS + FastAPI + Postgres) + 1 GiB × concurrency cap`. A per-client
  box at cap 4 ⇒ 8–16 GB. Enforce with the global semaphore + queue; bound individual runs
  with `max_turns` + wall-clock timeout; never reuse long-lived subprocesses — recycle.
- **A hand-written native harness (C) was considered and rejected** for memory savings:
  a native process cuts the runtime baseline (~10–50 MB vs 200–300 MB) but not the working
  state, so peak savings on real sessions are modest (~30–50%) — against months of
  engineering and permanent Claude Code parity-chasing, with no official C SDK. If
  tripwire (2) ever fires, the path is Go or Rust (official/first-class SDK support),
  not C — and only after concurrency caps, instance sizing, and compaction are exhausted.

## Verified SDK facts the design rests on (as of claude-agent-sdk 0.2.x, July 2026)

- `pip install claude-agent-sdk` — the Claude Code binary is **bundled**; no Node.js or
  separate CLI install required. Python 3.10+.
- Two entry points, both async:
  - `query(prompt, options)` — one-shot async generator; each call spawns a subprocess.
  - `ClaudeSDKClient` — long-lived, multi-turn; supports `interrupt()` and
    `set_permission_mode()` mid-session.
- **Sessions persist to disk** as JSONL under `~/.claude/projects/<encoded-cwd>/`. A session
  can be resumed in a *later process* via `ClaudeAgentOptions(resume=session_id)`, and forked
  with `fork_session=True`. Session IDs arrive on the init `SystemMessage` and on
  `ResultMessage.session_id`.
- Permission control for headless use: `permission_mode` (`default`, `dontAsk`, `acceptEdits`,
  `bypassPermissions`, `plan`, `auto`), `allowed_tools` / `disallowed_tools`
  (pattern-scoped, e.g. `Bash(rm *)`), and **`PreToolUse` hooks** returning
  allow/deny decisions — hooks are the recommended programmatic gate. Hooks are also our
  logging tap: every tool use passes through them, which is where activity events are emitted.
- **MCP servers are first-class** in `ClaudeAgentOptions(mcp_servers={...})` — this is how
  the AMA profile gets its PostgreSQL and MaluDB query tools.
- Streaming: `include_partial_messages=True` emits `StreamEvent`s (raw API deltas) alongside
  `SystemMessage` / `AssistantMessage` / `ResultMessage`.
- Cost: `ResultMessage.total_cost_usd`, `.usage`, `.model_usage` — **client-side estimates**;
  fine for quota heuristics, not for billing.
- Multi-tenant hygiene: `setting_sources=[]` (don't load `~/.claude` or `.claude/`),
  explicit `cwd` per workspace, `env={"CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1"}`.
- Resource model: one subprocess per active run, ~1 GiB RAM baseline each — concurrency
  must be capped and queued.
- Auth: `ANTHROPIC_API_KEY` env var (also Bedrock / Vertex / Foundry via `CLAUDE_CODE_USE_*`).

## Storage clarification: SDK JSONL vs the memories

The SDK's JSONL session files (`~/.claude/projects/<encoded-cwd>/`) are **not part of the
memory model**. They are the bundled Claude Code binary's private working state — the raw
transcript it needs to `resume` a session — an implementation detail we neither control nor
query, analogous to a process's heap. All queryable knowledge lives in the databases:
the runner translates the SDK's live message stream into the event schema, and that stream
is persisted to PostgreSQL 17 (record memory) and MaluDB (activity memory). Nothing exists
only in the JSONL.

Consequence to design for — the JSONL is host-local and therefore the fragile piece:

1. **Persistent volume** for the SDK state directory, so resume survives instance restarts
   (sufficient given one-instance-per-client — no cross-host routing).
2. **Context re-hydration fallback:** if resume state is lost, start a fresh SDK session
   seeded from the run history in Postgres (summary/replay). Lower fidelity than native
   resume, but makes JSONL loss non-fatal — possible precisely because the database is the
   system of record.
3. The SDK's `SessionStore` adapter (cross-host resumption) — verify during build; likely
   unnecessary under per-client instances.

## Core framework concepts (the extension points)

### 1. Agent Profile — *the* unit of extension
A named, declarative bundle that maps to `ClaudeAgentOptions`:

```yaml
name: code-reviewer
model: claude-opus-5            # SDK default if omitted
system_prompt: ...
tools:
  allowed: [Read, Glob, Grep]
  disallowed: ["Bash"]
permission_mode: dontAsk
mcp_servers:
  postgres: {command: ..., args: [...]}
  maludb:   {command: ..., args: [...]}
subagents: {...}
max_turns: 20
policy: read-only               # references a Policy (below)
workspace: ephemeral | persistent
```

Profiles live in a **PostgreSQL 17 `profiles` table from v1** (database-driven: created and
edited through the API; every change is itself a logged activity event). The YAML form above
is the seed/import format — built-ins in `profiles/` are loaded into the table at first
startup, not read at request time. A specific application = a set of profiles + optionally
custom policies/hooks — no core changes. The framework ships with at least: `general`,
`read-only`, and **`ama`** (the ask-me-anything profile).

### 2. Policy — permission and safety layer
Compiles down to `permission_mode` + tool lists + `PreToolUse` hooks. Built-ins
(`read-only`, `edit-in-workspace`, `full-sandbox`) plus an interface for custom policies.
**Every policy includes the activity-logging hook unconditionally** — logging is part of
the framework contract, not an opt-in.

### 3. Workspace Manager
Owns the `cwd` given to each session: per-session or per-tenant directories, repo checkout,
quotas, GC. Because SDK session state is keyed by cwd, workspace identity and session
identity are linked — this abstraction hides that.

### 4. Session Manager
Maps framework session IDs → SDK session IDs + workspace + profile. Two execution modes
behind one interface:

- **Mode A (default, stateless): `query()` + `resume`.** Each HTTP message spawns a fresh
  subprocess resuming the stored SDK session. Survives restarts, trivially scales.
- **Mode B (attached): held `ClaudeSDKClient`.** Needed for `interrupt()` and mid-session
  permission changes. Later.

### 5. Event/Run model — one schema, three consumers
Normalize SDK messages into framework events (`session.created`, `run.started`,
`agent.text`, `tool.use{name, input, before/after}`, `tool.result`,
`run.completed{cost, usage}`, `run.error`). The same event stream serves:

1. the **API** (SSE streaming + event-history endpoint),
2. the **record memory** (run/usage rows derived from terminal events),
3. the **activity memory** (every event appended to `log_events` → ingested into MaluDB).

This is the load-bearing convergence of the design: build the event schema once, and the
AMA capability, the audit trail, and the API surface all draw from it.

## Proposed API surface (v1)

```
POST   /v1/sessions                      create session {profile, workspace_opts, metadata}
GET    /v1/sessions                      list
GET    /v1/sessions/{id}                 status + metadata + usage totals
DELETE /v1/sessions/{id}                 delete (workspace GC per policy)

POST   /v1/sessions/{id}/messages        send a prompt; ?stream=true → SSE of events,
                                         else blocking JSON {result, usage, cost}
GET    /v1/sessions/{id}/events          persisted event history (pagination)
POST   /v1/sessions/{id}/interrupt       (Mode B only; 409 in Mode A)

POST   /v1/ask                           ask-me-anything: NL question → AMA profile run
                                         over Postgres MCP + MaluDB MCP

GET    /v1/profiles                      list registered profiles
GET    /v1/profiles/{name}               profile detail

GET    /healthz, /v1/usage               ops
```

- SSE (via `sse-starlette`) for v1 streaming; WebSockets can come with Mode B.
- A `202 + poll` async-job variant of `/messages` early — single agent turns can run minutes.
- Human-in-the-loop approvals: v1.1 (`GET/POST /v1/sessions/{id}/approvals/...`), but the
  event schema reserves the shapes now.

## Proposed project layout

```
app/
  main.py                 FastAPI app factory, lifespan (semaphore, registries, ingestion)
  api/
    sessions.py           routes
    ask.py                /v1/ask (AMA)
    profiles.py
    deps.py               auth dependency, request context
  core/
    config.py             pydantic-settings (API keys, limits, paths, DB/MaluDB conn)
    events.py             framework event schema (pydantic models) — the shared log schema
    errors.py
  agent/
    runner.py             wraps query()/ClaudeSDKClient; SDK-message → event translation
    options.py            Profile → ClaudeAgentOptions compiler
    profiles.py           profile registry (Postgres-backed; YAML seed importer)
    policies.py           Policy base + built-ins; PreToolUse hook assembly (incl. log tap)
    sessions.py           SessionManager
    workspaces.py         WorkspaceManager
  memory/
    store.py              record-memory store (PostgreSQL; sqlite fallback for dev)
    activity.py           log_events writer + MaluDB ingestion job
    mcp/                  MCP server configs/launchers for Postgres + MaluDB query access
profiles/                 built-ins: general.yaml, read-only.yaml, ama.yaml
tests/
```

## The memory model (design artifact — features are views over this)

**Record memory (PostgreSQL 17):**

1. **Session** — framework id, profile, workspace path, SDK session id, status, timestamps.
2. **Run** — one per message: session, prompt, result, usage, cost, duration, error.
3. **Profile** — registered agent definitions (PostgreSQL table; API-editable; YAML seeds).
4. **Approval** (v1.1) — pending/decided tool-permission requests.
5. **Usage rollups** — per key/profile/day (derivable; materialize if queries demand).

**Activity memory (MaluDB, via `log_events`):**

6. **LogEvent** — when / who / what / where / which / before-after, for every framework
   action and every agent tool use. Append-only. Exists from the first request the
   framework ever serves.

Every API feature — and every AMA answer — is a view over these six.

## Cross-cutting decisions (recommendations)

| Decision | Recommendation | Why |
|---|---|---|
| API auth | Static API keys (header) via dependency, per-key rate limits | Simple now; swap for tenant auth later |
| **Record store (DECIDED)** | **PostgreSQL 17 from the start** (sqlite only for unit tests) | The system of record per SaaS Plus+; the app is database-driven end to end |
| **Config style (DECIDED)** | **Database-driven** — profiles/policies are Postgres rows edited via the API; YAML is seed-only | Vibe coding and framework configuration both generate data; changes are logged activity |
| Activity transport | `log_events` table in Postgres → ingestion job → MaluDB | Durable + transactional with the run; ingestion decoupled |
| Concurrency | Global semaphore (4–8 runs) + per-key limits + queue | ~1 GiB/subprocess |
| Isolation | `setting_sources=[]`, explicit `cwd`, auto-memory disabled | No cross-tenant bleed |
| Cost | Record per-run usage/cost in Run rows | Quotas + AMA answers; not billing-grade |
| Timeouts | `max_turns` per profile + wall-clock timeout per run | SDK has no wall-clock cap |
| **Tenancy (DECIDED)** | **Single-tenant core; one instance per client** | Per-client Postgres + MaluDB = sovereign data (SaaS Plus+ dedicated model). The core never carries tenant ids — isolation is deployment-level |

Stack note: the SaaS Plus+ baseline app layer (Apache/PHP/HTMX) doesn't apply here because
this service *is* the agent component of that architecture — Python/FastAPI is required by
the Claude Agent SDK. The two memories are unchanged: PostgreSQL stays the record memory,
MaluDB stays the activity memory, exactly as the architecture prescribes.

## Open questions (need answers before build)

1. **MaluDB interfaces** — what is the ingestion API (bulk load? HTTP? file drop?) and the
   query interface? Does a MaluDB MCP server already exist, or is building one part of
   this project's scope? This is the biggest unknown in the plan.
2. **Log→MaluDB cadence** — continuous tail vs batch interval; what latency do activity
   questions tolerate ("what just happened?" vs "what happened last week?").
3. **Diff capture depth** — store full before/after file contents on Edit/Write tool events,
   or diffs only, or rely on git history in the workspace + log the commit ids?
4. **Anthropic auth** — with single-tenant-per-instance now decided, the natural answer is
   one Anthropic key per instance (per client), set in that instance's environment — cost
   attribution comes free. Confirm.
5. **Interrupt / approvals in v1** — suggest both v1.1.

> **Decided (2026-07-28): single-tenant core, one instance per client.** The core codebase
> has no tenant concept anywhere — no tenant ids in tables, routes, or workspaces. Client
> isolation is achieved by deployment: each client gets its own instance + its own
> PostgreSQL + its own MaluDB. This keeps the framework small and delivers data
> sovereignty structurally rather than by access control.

## Suggested build order

1. Skeleton: FastAPI app, config, health, API-key auth dependency.
2. **Event schema (`core/events.py`) + `log_events` writer** — the shared spine; everything
   else consumes it. Logging exists before the first real feature.
3. `agent/runner.py`: one-shot `query()` wrapper + SDK-message → event translation + tests.
4. Profiles: `profiles` table + registry + options compiler + YAML seed loader + CRUD
   endpoints; seed built-ins (`general`, `read-only`).
5. Sessions: create / send-message (blocking), record store, resume flow.
6. SSE streaming variant.
7. Policies + PreToolUse hooks (log tap + safety gates).
8. **MaluDB ingestion job** + Postgres MCP server config.
9. **`ama` profile + `POST /v1/ask`** (needs MaluDB MCP answer from open question 1).
10. Workspace manager + isolation hardening + concurrency caps + usage rollups.
