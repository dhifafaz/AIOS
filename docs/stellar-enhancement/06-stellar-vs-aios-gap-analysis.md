# 06 — Gap Analysis: Stellar vs AIOS

This doc is a side-by-side. For each architectural concern it states what
Stellar does today, what AIOS does, what the gap is, and how serious it is
for the end goal (Stellar as an AIOS-style platform with a management web
app, an AI Builder agent, and a parent/child/grandchild agent tree).

Severity legend:
- 🔴 Blocker — without this we cannot reach the end-state
- 🟠 Major — significant rework needed, but staged migration is possible
- 🟡 Minor — incremental improvement, can ship in any phase
- 🟢 Already aligned — Stellar matches or exceeds AIOS here

## 6.1 Summary table

| # | Concern | Stellar today | AIOS | Gap | Severity |
|---|---------|---------------|------|-----|----------|
| 1 | Resource abstraction | Per-skill / per-agent ad-hoc | 4 syscalls (LLM/Memory/Storage/Tool) | No unified syscall surface in Stellar | 🔴 |
| 2 | LLM routing | YAML config per deployment | `LLMAdapter` + Sequential/Smart router | No runtime fleet, no automatic fallback across providers | 🟠 |
| 3 | Concurrency / scheduling | Threadpool inside framework | FIFO/RR scheduler with per-resource queues | No fairness across users; LLM hogs everything | 🟠 |
| 4 | Memory | Optional flag, per-skill | First-class with auto-inject/extract + privacy filter | Cross-conversation memory not unified | 🟠 |
| 5 | Storage | External services + S3 + RAG API | LSFS — semantic file system | No semantic file primitive; RAG/docx/xlsx skills overlap | 🟡 |
| 6 | Tool registry | `tools/` + `skills/` parallel | `AutoTool` + MCP unified | Two taxonomies need to merge | 🟠 |
| 7 | Sandboxing | Docker | `virtual_env` + Docker | Stellar is heavier but works | 🟢 |
| 8 | Streaming | SSE v2 with reconnect | None | AIOS lags Stellar here | 🟢 (we keep Stellar's) |
| 9 | Auth & multi-tenant | Tier system, no RBAC | None | Need RBAC layer for the web app | 🔴 |
| 10 | Agent registry | Static (`source/agents/*`) | Cerebrum hub (remote) | Neither supports a *local* runtime registry | 🔴 |
| 11 | Agent lineage (parent/child) | None | None | Both lack it; we must build it | 🔴 |
| 12 | Agent-builds-agent | None | None | We must build it on the registry | 🔴 |
| 13 | Observability | Langfuse via flag | Per-syscall timings only | Need unified trace + metrics + audit | 🟠 |
| 14 | Cancellation | `POST /v2/cancel/{run_id}` (Redis flag) | None | Stellar wins; preserve | 🟢 (preserve) |
| 15 | Front-end | None | None (Terminal CLI only) | Build management web app | 🔴 |
| 16 | WhatsApp integration | Redis in / Kafka out | None | Stellar wins; preserve | 🟢 (preserve) |
| 17 | Skill packaging | `SKILL.md` + scaffolding tools | None | Stellar wins; promote to AIOS-side concept | 🟢 (preserve) |
| 18 | Config management | External config service | YAML file + `/core/refresh` | Different shape; merge | 🟡 |

## 6.2 The gaps that actually drive the project

Five items above are 🔴 Blocker. The whole enhancement plan in doc 07
revolves around closing them.

### 6.2.1 Unified syscall surface (#1)

Today, an `eb_labs.Agent` reaches directly into LLM clients, Redis, S3,
HTTP services. There is no single chokepoint to put policy, observability,
caching, or memory injection.

**Why it blocks the goal.** A Builder agent that produces a child agent
needs that child to be safe by default (rate limited, observable, memory
isolated). Without a syscall surface, every produced agent has to learn
those rules itself, which is unrealistic.

**Direction.** Introduce a `StellarKernelClient` with four methods —
`llm(...)`, `memory(...)`, `storage(...)`, `tool(...)` — and make every
agent class go through it. Existing direct integrations move behind tool
syscalls.

### 6.2.2 Local agent registry & lineage (#10, #11, #12)

These are three faces of the same problem: there is no way for a child
agent (let alone a grandchild) to *exist* without a code commit, and there
is no way to *track* the relationship if one did.

**Why it blocks the goal.** "AI builder agent inside the AIOS" is the
headline feature. It means: a user describes an agent in the management UI,
the Builder authors a system prompt + tool selection + skill bindings,
registers it in a local registry, and a *new agent* is now spawnable. That
new agent might in turn spawn helpers (grandchildren). None of this works
without:

- a `LocalAgentRegistry` (SQLite or Postgres table), and
- `parent_execution_id` propagated through the syscall surface, and
- a `/agents/tree/{root_id}` view in the kernel.

### 6.2.3 Auth & multi-tenant (#9)

A web app means multiple operators, multiple end users, multiple tenants.
AIOS has *zero* auth; Stellar has a tier system but no identity layer.

**Why it blocks the goal.** Builder authority must be scoped. "Who can
create agents", "who can see another team's agent tree", "which users
'own' which conversation memories" — none of those questions can be
answered without identity and RBAC.

**Direction.** Introduce a thin auth gateway between the web app and the
kernel. JWT-based, mapping user → tenant → role → allowed scopes. Apply
as FastAPI dependency on every kernel route except `/status`.

### 6.2.4 Management web app (#15)

The end-state is a web app. Neither system has one. Doc 08 specifies it.

## 6.3 Where Stellar already exceeds AIOS — preserve these

- **SSE streaming with `Last-Event-ID` resume.** Keep the SSE endpoint
  shape. The kernel grows a `stream` mode on its `/query`-equivalent or a
  parallel SSE wrapper rather than replacing what works.
- **Cancellation.** Redis-flagged cancel is well understood; bring it
  forward as a kernel concept (`POST /agents/{id}/cancel`).
- **WhatsApp consumer.** Don't refactor the Redis-in / Kafka-out shape;
  refactor what it *calls into* (the kernel) but keep the consumer as a
  thin adapter.
- **Skill packaging (`SKILL.md`).** Promote this to a first-class AIOS
  concept. AIOS's tool registry doesn't have a documented declarative
  format; Stellar's does. We can adopt `SKILL.md` as the "tool capsule"
  format kernel-wide.

## 6.4 Where AIOS exceeds Stellar — adopt these

- **Syscall queues + scheduler.** Even if we keep `eb_labs.Agent` as the
  core class, the request path should funnel through queues so that
  fairness and time-slicing become possible.
- **Memory provider abstraction with auto-inject/extract.** Stellar's
  `--enable-long-term-memory` flag can be replaced by AIOS's `MemoryManager`
  with `auto_inject: true` / `auto_extract: true`. Mem0 / Zep become drop-in
  options.
- **`AutoTool` registry + MCP server.** A single registry of named tools
  that any agent can resolve. Stellar's `tools/` + `skills/` collapse into
  this with `SKILL.md` as the declarative format.
- **`virtual_env` per-tool.** Cheaper than Docker for many tools; keep
  Docker for actually-untrusted code.
- **Smart routing + sequential fallback** at the LLM layer. Replaces the
  per-deployment `--llm-config-path` static choice.

## 6.5 The neutral zone — both sides need work

- **Lineage of agents (parent/child/grandchild).** Neither has it. New
  feature for both.
- **Local agent registry / agent-builds-agent.** Neither supports it. New
  feature for both.
- **Web management UI.** Neither has it. New product for both.
- **Auth/RBAC at the kernel.** Neither has it. New layer for both.

These are the items that get implemented from scratch in doc 07's
enhancement plan, not by porting code from one side to the other.

## 6.6 Risk register specific to this migration

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| `eb_labs.Agent` semantics not fully reproducible inside the AIOS execution model | Medium | High | Phase 1 keeps `eb_labs.Agent` and only wraps it in a `StellarKernelClient`; no agent-class rewrite required initially |
| Memory provider migration loses existing user history | Low | High | Run shadow-write to new memory store for N weeks; cut over only when retrieval parity is verified |
| Builder agent produces unsafe code or unsafe prompts | Medium | High | All Builder outputs go through static validation (`SKILL.md` schema check, allowed-tools whitelist), then a human-approval gate for first publish; auto-publish only inside a sandbox tenant |
| SSE event semantics drift between old and new kernels | Medium | Medium | Keep `stellar_sse_v2.py` as the user-facing surface during the migration; only its backend implementation changes |
| Lineage tracking adds latency on hot path | Low | Low | Lineage is an append-only DB write outside the syscall critical path |
| Multi-provider routing destabilises tone / outputs | Medium | Medium | Keep "pinned model" mode on a per-agent basis as an override |

Doc 07 turns this into a phased plan.
