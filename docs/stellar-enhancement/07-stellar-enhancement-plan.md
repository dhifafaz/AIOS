# 07 — Stellar Enhancement Plan

This is the concrete plan to evolve Stellar NextGen into **Stellar AIOS**:
an AIOS-style platform where (a) a kernel owns shared resources, (b) agents
are organised as a runtime-mutable tree, (c) an AI Builder agent can author
new agents, and (d) a management web app is the primary operator surface.

## 7.1 Target architecture (the *after* picture)

```
┌─────────────────────────────────────────────────────────────────┐
│                  Stellar Management Web App                     │
│       (React/Next.js · Vite · auth via JWT against gateway)     │
└──────────────────┬─────────────────────────────────┬────────────┘
                   │ REST (control plane)            │ SSE/WS (data plane)
        ┌──────────▼─────────────────────────────────▼───────────┐
        │                    Auth Gateway                        │
        │  (FastAPI + JWT + tenant-scoped permissions, RBAC)     │
        └──────────┬─────────────────────────────────────────────┘
                   │
        ┌──────────▼──────────────────────────────────────────────┐
        │                Stellar Kernel (FastAPI)                 │
        │  /v3/agents/submit · /v3/agents/{id}/{stream,cancel}    │
        │  /v3/agents/registry · /v3/agents/tree/{root}           │
        │  /v3/query (LLM/Memory/Storage/Tool syscalls)           │
        │  ┌────────────┬──────────┬──────────┬───────────────┐   │
        │  │ LLMAdapter │Scheduler │  Memory  │ Tool + MCP    │   │
        │  └────────────┴──────────┴──────────┴───────────────┘   │
        │       Storage (LSFS)         AgentRegistry (SQLite/PG)  │
        └──────────┬──────────────────────────────────────────────┘
                   │
   ┌───────────────┼─────────────────────────────────────────────┐
   │               │                                             │
┌──▼──┐    ┌───────▼────────┐    ┌──────────────────────────┐
│WApp │    │  REST front-end│    │ Builder agent (writes to │
│cons │    │  (legacy 8093) │    │ AgentRegistry)           │
└─────┘    └────────────────┘    └─────────┬────────────────┘
                                           │ spawns
                                  ┌────────▼──────────┐
                                  │  child agent      │
                                  │  (parent_id=...)  │
                                  └────────┬──────────┘
                                           │ spawns
                                  ┌────────▼──────────┐
                                  │  grandchild agent │
                                  └───────────────────┘
```

## 7.2 Design principles

1. **Don't replace what works.** SSE v2, WhatsApp consumer, Docker
   sandbox, `SKILL.md`, and the existing 11 agents stay. We change what's
   *behind* them, not the surface.
2. **Kernel is the chokepoint.** Every LLM call, memory op, storage op,
   and tool call from any Stellar agent goes through the kernel. Direct
   provider SDKs are removed from agent code.
3. **Agents are data, not just code.** A Stellar agent is defined by a
   row in `AgentRegistry` plus an executable class. The registry can be
   read at runtime, written by the Builder, and edited via the web app.
4. **Lineage is mandatory.** Every spawn carries a `parent_execution_id`
   (or `null` for root). The tree is queryable.
5. **Tenancy is non-optional.** Every kernel call carries a tenant ID;
   memories, tools, and registry entries are scoped by tenant.
6. **Backwards compatibility.** Phase 1 ships behind a `STELLAR_KERNEL=on`
   flag; legacy paths keep working.

## 7.3 The data model additions

Three tables/collections we don't have today:

### `AgentRegistry`

```
agent_id       TEXT PRIMARY KEY      -- e.g. "tenant-acme/legal-helper"
tenant_id      TEXT NOT NULL
display_name   TEXT
description    TEXT
agent_class    TEXT NOT NULL         -- e.g. "stellar_assistant"
system_prompt  TEXT
allowed_tools  TEXT[]                -- list of tool names
skill_ids      TEXT[]                -- list of skill ids
llm_config     JSONB                 -- pinned model or fleet name
created_by     TEXT                  -- user id OR 'builder:<builder_run_id>'
parent_agent   TEXT                  -- nullable; if produced by another agent
status         TEXT                  -- draft | published | retired
created_at     TIMESTAMP
updated_at     TIMESTAMP
```

### `AgentExecution`

```
execution_id        BIGINT PRIMARY KEY
agent_id            TEXT REFERENCES AgentRegistry
tenant_id           TEXT
parent_execution_id BIGINT NULLABLE    -- ← lineage
root_execution_id   BIGINT             -- denormalised top of tree
session_id          TEXT
user_id             TEXT
input               JSONB
result              JSONB
status              TEXT               -- queued | running | completed | failed | cancelled
started_at          TIMESTAMP
ended_at            TIMESTAMP
metrics             JSONB              -- waiting_time, turnaround_time, tokens, cost
```

### `BuilderArtifact`

```
artifact_id    UUID PRIMARY KEY
builder_run_id BIGINT     -- AgentExecution that produced this
agent_id       TEXT       -- proposed agent_id
proposal       JSONB      -- {system_prompt, allowed_tools, skill_ids, ...}
review_status  TEXT       -- pending_review | approved | rejected
reviewer       TEXT
notes          TEXT
created_at     TIMESTAMP
```

## 7.4 The phased migration

### Phase 0 — Foundations (1 sprint)

Goal: a non-breaking environment where the new kernel can be developed
alongside the existing service.

- [ ] Add `stellar/kernel/` (new package) inside the existing repo;
      empty FastAPI app served on a new port (8090).
- [ ] Pull in AIOS's `aios/llm_core/`, `aios/scheduler/`,
      `aios/syscall/`, `aios/hooks/` as dependencies (or vendor).
- [ ] Define the `StellarKernelClient` SDK with stubs:

```python
class StellarKernelClient:
    def __init__(self, agent_name: str, tenant_id: str,
                 parent_execution_id: int | None = None): ...
    def llm(self, messages, *, tools=None, stream=False): ...
    def memory(self, op, **kwargs): ...
    def storage(self, op, **kwargs): ...
    def tool(self, name, params): ...
    def spawn_agent(self, agent_id: str, task: str) -> int: ...
```

- [ ] Postgres schema: `AgentRegistry`, `AgentExecution`,
      `BuilderArtifact`. Migration scripts under `migrations/`.
- [ ] Auth gateway scaffold (FastAPI + python-jose). `Depends(verify_jwt)`
      on a single test endpoint.
- [ ] Backfill: import the 11 existing Stellar agents into
      `AgentRegistry` as system-tenant entries.

**Exit criteria.** New kernel boots, `/v3/status` returns 200, registry
has 11 rows, the gateway rejects unsigned requests.

### Phase 1 — Syscall surface for one agent (1–2 sprints)

Goal: prove the chokepoint pattern with a single agent.

- [ ] Pick `stellar_assistant` as the pilot.
- [ ] Replace its direct LLM client calls with
      `StellarKernelClient.llm(...)`. Same prompts, same outputs.
- [ ] Wire LLM syscalls through `LLMAdapter` (configured with the
      provider this agent uses today, sequential routing).
- [ ] Wire one tool — e.g. RAG — through `tool(...)` syscalls; the tool
      itself stays where it is.
- [ ] Side-by-side test: route a small fraction of SSE traffic to the
      kernel-backed pilot; compare token output and latency.

**Exit criteria.** Pilot runs in production for 1 week with output
parity (≥ 99% match on a held-out conversation set) and ≤ 10% latency
overhead.

### Phase 2 — Memory + Storage migration (2 sprints)

- [ ] Pick a memory provider per `aios/memory/providers/`. Default:
      `mem0` for low-overhead; `zep` for tenants needing graph context.
- [ ] Turn on `auto_inject: true` for the pilot. Run shadow extractor
      (`auto_extract: true`) for 2 weeks before flipping it on for
      real injection.
- [ ] Migrate the `rag` skill behind LSFS: keep the external RAG service
      as a tool, but index uploaded documents into LSFS in parallel.
      Decide which retrieval path wins per query.

**Exit criteria.** A new conversation in WhatsApp recalls a fact from a
prior conversation 7 days ago for the pilot tenant.

### Phase 3 — Lineage + AgentExecution table (1 sprint)

- [ ] Every kernel agent submission writes an `AgentExecution` row.
- [ ] `StellarKernelClient.spawn_agent(...)` writes a child row with
      `parent_execution_id` set.
- [ ] New endpoint `GET /v3/agents/tree/{root_id}` returns the recursive
      tree.
- [ ] Cancellation propagates: cancelling a parent cancels all
      descendants. Implementation: write a Redis flag keyed by
      `root_execution_id`; the syscall executor checks before each
      blocking call.

**Exit criteria.** A dev-tools page in the web app can render a 3-deep
agent tree with live status.

### Phase 4 — Migrate remaining agents (3 sprints)

Move each of the 10 other agents (`legal_intelligence`, `media_intelligence`,
…) onto the kernel. One per sub-sprint:

- [ ] `dashboard_architect`, `dynamic_dashboard`
- [ ] `media_intelligence`, `legal_intelligence`
- [ ] `financial_intelligence`, `statistic_intelligence`
- [ ] `stellar_team` (multi-agent orchestrator) — last, so it can
      use kernel-native spawning
- [ ] `custom_assistant`, `stellar_adaptive`

**Exit criteria.** The legacy direct-provider code path is dead and can
be deleted.

### Phase 5 — Local Agent Registry + Builder agent (2 sprints)

- [ ] Replace `cerebrum.manager.agent.AgentManager` with
      `LocalAgentManager` that:
  - looks up agents in `AgentRegistry` first
  - falls through to the upstream hub if not found and config allows
  - exposes `add_agent(...)` and `update_agent(...)` (DB writes)
- [ ] Implement the **Builder agent** as a normal Stellar agent.
      Inputs: a natural-language description from the web app; outputs:
      a `BuilderArtifact` row in `pending_review`.
- [ ] Web app review screen: approve / reject / edit a `BuilderArtifact`.
      On approve, the artifact becomes an `AgentRegistry` row with
      `status='published'`.
- [ ] Builder safety rails:
  - Static validation of `SKILL.md`-style frontmatter
  - `allowed_tools` must be a subset of tenant-allowed tools
  - LLM prompt scanned for known prompt-injection patterns
  - First publish always requires human approval; later edits can be
    auto-approved if the tenant turns on `builder.autopublish=true`.

**Exit criteria.** A non-engineer can describe an agent in the web app,
and after one human approval it can be invoked from WhatsApp.

### Phase 6 — Scheduler & Context (1 sprint)

- [ ] Turn on the FIFO scheduler with batched LLM dispatch. Start in
      shadow mode (logs only).
- [ ] After 1 week of stable shadow, switch traffic over.
- [ ] Optional: enable Round-Robin scheduler + `SimpleContextManager`
      for tenants whose long-running calls cause head-of-line blocking.

**Exit criteria.** P99 wait time on Memory and Storage syscalls is not
affected by long-tail LLM calls.

### Phase 7 — Auth, RBAC, multi-tenant hardening (2 sprints)

- [ ] Tenant model: every kernel call carries `tenant_id`.
- [ ] RBAC roles: `admin`, `agent_author`, `operator`, `viewer`.
- [ ] Audit log: every registry write, every agent execution starting,
      every Builder approve/reject.
- [ ] Memory partitioning by tenant. Storage partitioning by tenant.
      Validate cross-tenant leaks with a red-team test.

**Exit criteria.** Two tenants on the same deployment cannot read each
other's memories, registry, or executions in any code path.

### Phase 8 — Web app GA (parallel with phases 3–7)

See doc 08.

## 7.5 What gets deleted (eventually)

Once the migration is done:

- `--llm-config-path` static selection — replaced by per-agent `llm_config`
  in `AgentRegistry`.
- Direct provider SDK calls in agent code.
- Skill / tool taxonomy duplication. Skills become tool capsules; tools
  become a flat registry.
- `--enable-long-term-memory` flag — memory is always on, configured per
  tenant.
- `controller/` request routing — superseded by the kernel router.

## 7.6 What gets added

- `stellar/kernel/` package
- `stellar/kernel_client/` SDK package (used by every agent)
- `stellar/registry/` (DB models + migrations)
- `stellar/builder/` (Builder agent + artifact validation)
- `stellar/auth/` (gateway + RBAC)
- `stellar/web/` (the management web app — see doc 08)

## 7.7 Concrete file-level changes (top 20)

This is what a code reviewer should expect to see on day one of the
migration:

| # | File / module | Change |
|---|----------------|--------|
| 1 | `source/agents/base.py` | Inject `StellarKernelClient`; add `tenant_id`, `parent_execution_id` to constructor |
| 2 | `source/agents/stellar_assistant.py` | Replace direct LLM client with `kernel.llm(...)` |
| 3 | `source/services/llm_service.py` | Wrap as a kernel-side LLMAdapter config; eventually remove |
| 4 | `source/controller/*` | Reduce to a thin SSE adapter that calls `POST /v3/agents/submit` |
| 5 | `source/server/stellar_sse_v2.py` | Re-target to kernel; `/v2/*` shape unchanged |
| 6 | `source/server/stellar_whatsapp.py` | Same — calls kernel instead of legacy controller |
| 7 | `source/skills/rag/*` | Adapter to LSFS + retain external RAG as fallback |
| 8 | `source/tools/*` | Migrate registrations to `AutoTool`-compatible registry |
| 9 | `source/skill-creator/*` | Update validator to also check `AgentRegistry` compatibility |
| 10 | `stellar/kernel/launch.py` | New: FastAPI app, mirrors `runtime/launch.py` shape |
| 11 | `stellar/kernel_client/__init__.py` | New: `StellarKernelClient` |
| 12 | `stellar/registry/models.py` | New: SQLAlchemy / Pydantic models for the three tables |
| 13 | `stellar/registry/local_agent_manager.py` | New: replaces `cerebrum.manager.agent.AgentManager` |
| 14 | `stellar/builder/agent.py` | New: Builder agent class |
| 15 | `stellar/builder/validate.py` | New: artifact validation |
| 16 | `stellar/auth/gateway.py` | New: FastAPI gateway |
| 17 | `stellar/auth/rbac.py` | New: role/permission map |
| 18 | `stellar/web/` | New: management web app (see doc 08) |
| 19 | `migrations/0001_init.sql` | New: AgentRegistry, AgentExecution, BuilderArtifact |
| 20 | `docker-compose.yaml` | Add `stellar-kernel` service on 8090, `stellar-web` on 3000 |

## 7.8 Acceptance criteria for "Stellar AIOS v1"

A single sentence that has to be demonstrably true at the end:

> An operator logs into the management web app, describes an agent in
> natural language, approves the Builder's draft, and one minute later a
> WhatsApp user can talk to that brand-new agent — and the operator can
> watch the full parent/child execution tree update live in the UI.

Doc 08 covers the front-end side of that sentence.
