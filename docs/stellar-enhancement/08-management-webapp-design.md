# 08 — Management Web App Design

The web app is the human surface for **Stellar AIOS**. It is the place where
operators discover, configure, build, supervise, and converse with agents.
It is also where the AI Builder agent meets a reviewer.

## 8.1 Audience and personas

| Persona | What they do in the app |
|---------|-------------------------|
| **Tenant Admin** | Manages users, roles, API keys, tenant-level config |
| **Agent Author** | Reviews / edits Builder artifacts, publishes agents, manages skills |
| **Operator** | Watches running agents, cancels misbehaving runs, inspects memories |
| **End User** (optional) | Opens a chat surface to talk to a tenant-published agent |
| **Auditor / Compliance** | Reads logs, exports audit trails, can't write |

RBAC roles match: `admin`, `agent_author`, `operator`, `viewer`,
`end_user`.

## 8.2 Top-level information architecture

```
/login
/dashboard
/agents
   /agents/registry            ← list / filter all published agents
   /agents/{id}                ← detail + recent runs
   /agents/{id}/edit
   /agents/new                 ← Builder entry point
   /agents/builder/{run_id}    ← Builder progress + draft preview
/runs
   /runs/{root_execution_id}   ← execution tree visualizer
/conversations                 ← live SSE chat surface (operator + end user)
/memories
   /memories/search            ← semantic search across tenant memories
   /memories/{id}              ← detail + provenance
/tools
   /tools/registry
   /tools/{name}
/skills
   /skills/registry
   /skills/{id}
/observability
   /traces
   /metrics
   /audit
/settings
   /settings/tenant
   /settings/users
   /settings/llm-fleet
   /settings/integrations      ← WhatsApp number, Kafka, S3, MCP endpoints
```

## 8.3 Key screens

### 8.3.1 Agent Tree (the headline screen)

```
RUN #482910  · root: "stellar_team"  · running 14s · tenant: acme
┌───────────────────────────────────────────────────────────────┐
│ ● stellar_team               running   14.2s                  │
│ ├── ● legal_intelligence     running   12.8s                  │
│ │   ├── ✓ rag.search         done      0.9s                   │
│ │   └── ● indonesian-law     running    8.1s                  │
│ │       └── ✓ tool: kg_query done      0.4s                   │
│ └── ✓ statistic_intelligence done       3.2s                  │
└───────────────────────────────────────────────────────────────┘
[ Cancel run ] [ Inspect memory ] [ Open trace ]
```

Each node shows agent id, status, elapsed, and click-through to:
- the prompt + LLM response (raw)
- the tools it called
- the memories that were auto-injected
- the syscall timings (`waiting_time`, `turnaround_time`)

This screen is the single most important reason to ship the web app.
Today an operator has *no way* to see what a multi-agent team is doing.

### 8.3.2 Builder workflow

Three steps, all in-app:

1. **Describe** (`/agents/new`)
   - Free-text description ("a polite agent that helps small Indonesian
     businesses prepare quarterly tax filings")
   - Choose base class (`stellar_assistant` by default)
   - Choose tenant-allowed tools and skills (multi-select)
   - Submit → kicks off a Builder run

2. **Watch** (`/agents/builder/{run_id}`)
   - Live SSE stream of the Builder agent's reasoning
   - As soon as it produces a draft, render the preview pane below

3. **Review** (`/agents/builder/{run_id}` review tab)
   - System prompt (editable)
   - Allowed tools / skills (editable, with warnings when scope expands)
   - LLM config (pinned model or fleet)
   - Diff against any previous version of the same agent_id
   - **Approve & publish** → registry row goes `status='published'`,
     agent is immediately invokable
   - **Reject** → artifact archived with reviewer notes

Safety: an agent that requests a tool the tenant doesn't allow shows an
inline error and cannot be approved.

### 8.3.3 Conversation surface

Two modes:

- **Operator mode.** Picks any in-flight conversation (from WhatsApp or
  REST) and shadows it: live transcript + auto-injected memories + tools
  used. Read-only by default; with `operator` role a "intervene" button
  lets a human send a turn on behalf of the agent (logged in audit).
- **End-user mode.** A clean chat UI for testing an agent before
  publishing to WhatsApp. No "intervene" button. Useful as the Builder's
  test harness: "preview this agent before publish".

Both use SSE; both reuse the existing `stellar_sse_v2.py` event format so
backend changes are minimal.

### 8.3.4 Memory inspector

For tenants with `auto_extract: true`, a lot of state accumulates
silently. The memory inspector exposes:

- semantic search over tenant memories
- per-memory provenance: which agent / run / conversation produced it
- delete (with audit) and "freeze" (cannot be auto-updated)
- per-user memory views: "what does Stellar know about user X?" (with
  the right RBAC; this is sensitive)

### 8.3.5 LLM fleet management

A first-class screen for the AIOS-style LLM fleet:

- list of configured providers and models
- per-model rolling stats: success rate, P95 latency, $/1k tokens
- routing strategy toggle (Sequential vs Smart)
- pinning: a particular agent_id can be forced to a particular model

This replaces Stellar's `--llm-config-path` per-deployment choice with a
runtime, per-agent decision.

## 8.4 Tech stack

Recommended:

- **Frontend.** Next.js 15 (App Router) + TypeScript + Tailwind +
  shadcn/ui. Server components for the heavy list pages; client
  components for streaming surfaces.
- **State.** TanStack Query for REST cache; native EventSource (SSE) for
  streams.
- **Auth.** NextAuth.js wrapping the FastAPI gateway's JWTs. Refresh
  tokens stored httpOnly.
- **Realtime tree updates.** SSE channel `/v3/runs/{root}/events` that
  the kernel emits whenever an `AgentExecution` row changes.
- **Charts.** Recharts for syscall timing histograms; ELK or D3 for the
  agent tree.
- **Code editor (Builder review).** Monaco with the system prompt as
  Markdown and a diff view.

Avoid:
- A bespoke WebSocket protocol — SSE is enough and matches what's
  already there.
- A separate analytics DB at v1 — query Postgres + Redis directly until
  cardinality demands more.

## 8.5 API the web app needs from the kernel

All under `/v3/`, all auth-required (Bearer JWT).

### Control plane

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v3/agents/registry`                    | list agents, filter by tenant/status |
| GET    | `/v3/agents/registry/{agent_id}`         | full registry row |
| POST   | `/v3/agents/registry`                    | publish (admin/agent_author) |
| PATCH  | `/v3/agents/registry/{agent_id}`         | edit |
| POST   | `/v3/agents/registry/{agent_id}/retire`  | retire |
| POST   | `/v3/agents/submit`                      | submit (returns execution_id) |
| GET    | `/v3/agents/{execution_id}/status`       | status |
| POST   | `/v3/agents/{execution_id}/cancel`       | cancel + propagate |
| GET    | `/v3/agents/tree/{root_execution_id}`    | recursive tree of executions |
| POST   | `/v3/builder/runs`                       | start a Builder run |
| GET    | `/v3/builder/runs/{run_id}/artifact`     | latest draft |
| POST   | `/v3/builder/runs/{run_id}/approve`      | publish artifact |
| POST   | `/v3/builder/runs/{run_id}/reject`       | reject |
| GET    | `/v3/memories/search?q=...`              | semantic search |
| GET    | `/v3/memories/{id}`                      | memory detail |
| DELETE | `/v3/memories/{id}`                      | delete (audited) |
| GET    | `/v3/tools/registry`                     | list tools |
| GET    | `/v3/skills/registry`                    | list skills |
| GET    | `/v3/observability/traces?…`             | traces |
| GET    | `/v3/observability/audit?…`              | audit log |
| POST   | `/v3/settings/llm-fleet`                 | update fleet config |

### Data plane

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v3/agents/{execution_id}/stream`       | SSE: live events for a single execution (token, tool-call, memory hit, status) |
| GET    | `/v3/runs/{root_execution_id}/events`    | SSE: status changes anywhere in the tree (for the tree visualizer) |
| GET    | `/v3/builder/runs/{run_id}/stream`       | SSE: builder reasoning + draft updates |

## 8.6 Realtime: how the agent tree stays live

When any node in a run changes status:

1. The kernel writes the new `AgentExecution` row.
2. It also `XADD`s an event to a Redis stream keyed by
   `run_events:{root_execution_id}`.
3. The web app's open SSE subscription to `/v3/runs/{root}/events` reads
   the stream and pushes the event.
4. The frontend updates the relevant tree node.

This is a borrowed pattern from `stellar_sse_v2.py` (Redis-backed event
persistence) — explicitly preserved because it works.

## 8.7 Security model (summary)

- **Identity.** OAuth/OIDC for login (Google or tenant-issued); JWT for
  API.
- **Tenancy.** Every JWT carries `tenant_id`. Kernel rejects any request
  whose body / path references a different tenant.
- **RBAC.** Five roles (see 8.1), checked at FastAPI dependency level.
- **Builder approvals.** First publish requires `agent_author`. Edits to
  an existing agent inherit the same scope; if the edit broadens
  `allowed_tools`, re-approval is required.
- **Memory privacy.** A user's memories are visible only to admins of
  the user's tenant. End users see only their own.
- **Audit.** Append-only audit log on every registry write, every
  approve/reject, every memory deletion, every cancellation.

## 8.8 What v1 of the web app must include (cut list)

We will *not* ship everything in 8.3 in the first release. The cut for
v1:

**In:**
- Login + tenant context
- Agent registry list + detail (read)
- Builder workflow end-to-end (describe → watch → review → publish)
- Run tree visualizer with live SSE updates
- Conversation surface in operator (read-only) mode
- Settings: users, LLM fleet basic config

**Out (v2 or later):**
- Memory inspector beyond search-and-delete
- Skill registry CRUD (skills stay file-based at v1)
- Observability metrics dashboards (we surface raw timings; no charts)
- End-user chat surface (operators use the conversation page)
- Audit log UI (logs are queryable in DB; no in-app viewer)

## 8.9 How the web app changes the company-internal story

Today, "what is Stellar?" is "a WhatsApp number that talks to AI". After
this work, the answer becomes:

> Stellar is a tenant-aware AI agent platform. You log in, you build
> agents, you publish them; once published they're reachable from
> WhatsApp, REST, or the in-app chat. We use AIOS-style primitives —
> a kernel that owns LLMs, memory, storage and tools; a scheduler;
> a syscall surface — so an agent that we built last quarter behaves
> the same as one built by a non-engineer through the Builder ten
> minutes ago. WhatsApp is one front door, not the whole product.

Doc 07 lists the engineering work to make this true; this doc lists the
UX that makes the work visible and useful.
