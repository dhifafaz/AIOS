# 05 — Stellar NextGen: Current Architecture

This is a faithful summary of the existing Stellar service as it ships today
(based on the project README provided by the Stellar team). It is the
*before* picture against which the rest of the docs measure change.

## 5.1 What Stellar is right now

Stellar NextGen is a WhatsApp-facing AI service built on the **eb_labs**
agent framework. It exposes:

- a **REST API** (`stellar_api.py`, port 8093) for synchronous agent calls
  with sessions and file uploads
- an **SSE streaming API** (`stellar_sse_v2.py`, port 8092) for token-level
  streaming with Redis-backed event persistence and reconnection support
- a **WhatsApp consumer** (`stellar_whatsapp.py`) that pulls inbound
  messages from a Redis queue and publishes responses to Kafka
- an **interactive CLI** (`main.py`)

All four entry points share the same `source/` codebase and the same CLI
arg surface (`source/config/stellar_config.py`).

## 5.2 The architecture diagram (from Stellar's README)

```
                 ┌──────────────┐
                 │   WhatsApp   │
                 │   (Redis Q)  │
                 └──────┬───────┘
                        │
┌────────────┐   ┌──────▼───────┐   ┌────────────┐
│  SSE API   │──►│  Controller  │◄──│  REST API  │
│ (v2:8092)  │   │   (Router)   │   │   (:8093)  │
└────────────┘   └──────┬───────┘   └────────────┘
                        │
              ┌─────────▼──────────┐
              │    Agent / Team    │
              │  (eb_labs.Agent)   │
              └─────────┬──────────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
    ┌────▼────┐   ┌─────▼─────┐  ┌─────▼────┐
    │  Tools  │   │  Skills   │  │  Hooks   │
    │ (MCP,   │   │ (RAG,     │  │ (pre /   │
    │  local) │   │  crawl..) │  │  post)   │
    └─────────┘   └───────────┘  └──────────┘
```

## 5.3 Source layout

```
source/
├── main.py                   # Interactive CLI entry point
├── server/
│   ├── stellar_sse_v2.py     # SSE streaming server (primary)
│   ├── stellar_api.py        # REST API server
│   ├── stellar_whatsapp.py   # WhatsApp queue consumer
│   └── stellar_sse.py        # Legacy SSE server
├── agents/                   # 11 agent implementations
├── teams/                    # Multi-agent team orchestration
├── controller/               # Request routing (the "kernel" today)
├── services/                 # LLM service, similarity service
├── skills/                   # 16 modular skill packages
├── skill-creator/            # Skill scaffolding tools
├── tools/                    # Tool implementations (MCP, local)
├── hooks/                    # Pre/post/tool execution hooks
├── models/                   # Pydantic data models
├── config/                   # CLI args + settings
├── constants/                # Agent IDs, model aliases, tier defs
├── db_clients/               # Redis, Kafka, S3 clients
├── llm_configs/              # LLM provider YAML configs
├── libs/                     # Custom eb_labs extensions
├── utils/                    # Misc utilities
├── docs/                     # Internal docs
└── .env                      # Environment variables
```

## 5.4 Agents (the static roster)

Eleven agents, selected via `--agent`:

| Agent ID | Role |
|----------|------|
| `stellar_assistant` | General-purpose AI assistant (default) |
| `custom_assistant` | Customizable template |
| `stellar_adaptive` | Adaptive behavior assistant |
| `stellar_team` | Multi-agent team orchestration |
| `dashboard_architect` | Dashboard design + generation |
| `dynamic_dashboard` | Dynamic dashboard creation |
| `media_intelligence` | Media + image analysis |
| `legal_intelligence` | Legal document analysis |
| `financial_intelligence` | Financial data analysis |
| `statistic_intelligence` | Statistical data analysis |

All inherit from a `BaseAgent` that itself extends `eb_labs.Agent`. They
share LLM init, Redis integration, skill loading, Docker sandbox, and
pre/post hooks.

This roster is **static**: adding a new agent is a code change + restart.
There's no in-memory or runtime way to introduce a new vertical.

## 5.5 Skills (the capability fleet)

Sixteen-plus skills under `source/skills/`:

`bps · docx · history · knowledge-graph · indonesian-law ·
media-analytics · multimodal · orchestrator · rag · research ·
stencil-infographic · todo · visualization · web-crawler · xlsx`

Each skill has its own `SKILL.md` (YAML frontmatter + docs) describing
purpose and `allowed-tools`. There's a `skill-creator` toolchain for
scaffolding/validating/packaging:

```
source/skill-creator/scripts/
  init_skill.py        # scaffold from template
  quick_validate.py    # YAML + structure checks
  package_skill.py     # produce a distributable bundle
```

Skills and `tools/` are two parallel taxonomies. Skills bundle
prompt-instructions + which tools they allow; tools are concrete callable
functions / MCP integrations. An agent ends up with a *set of skills*, each
of which may transitively grant a *set of tools*.

## 5.6 LLM configuration

Provider routing is selected per-deployment via `--llm-config-path`, which
points to a YAML in `source/llm_configs/`:

```yaml
# example: openrouter_auto.yaml
llm_config:
  provider: "openrouter"
  agent_model: "auto"
  compression_token_limit: 60000
  completion_kwargs: { temperature: 0.6, timeout: 180 }

llm_tool_config:
  provider: "openrouter"
  tool_model: "openai/gpt-oss-20b"

vlm_config:
  provider: "openrouter"
  vlm_model: "google/gemini-2.5-flash-lite"
```

Available configs include `openrouter_auto`, `openrouter_glm`,
`anthropic_claude`, `openai_gpt`, plus others. Each deployment is pinned to
one config; switching means redeploy. Multi-provider fallback is per-config,
not per-fleet.

## 5.7 Stateful infrastructure

- **Redis** — sessions, SSE event persistence, cancellation flags, queue
  for inbound WhatsApp messages.
- **Kafka** — outbound: WhatsApp responses are produced to a topic.
- **Docker** — code-execution sandbox for skills that run untrusted code
  (visualization, scripting, etc.).
- **External services**:
  - `STELLAR_CONFIG_BASE_API` — fetches application-level config by name
    (`general`, `dev`, `operasi_ketupat_pipeline`, …).
  - `DOCUMENT_RAG_BASE_API` — RAG service.
  - `VISUALIZATION_BASE_API` — visualization rendering.
  - `AUDIO_TRANSCRIBER_BASE_API` — audio → text.
  - Multiple MCP endpoints (Government KG, BPS statistics, Stellar SQL, …).

## 5.8 SSE API — the closest thing to a kernel right now

Port 8092 (`stellar_sse_v2.py`):

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/v2/create_task`         | Create a new agent task |
| GET  | `/v2/stream/{run_id}`     | SSE event stream (supports `Last-Event-ID`) |
| GET  | `/v2/task/{run_id}`       | Get task status & metadata |
| GET  | `/v2/replay/{run_id}`     | Replay events for a completed task |
| POST | `/v2/cancel/{run_id}`     | Cancel a running task |

Comparing to AIOS: this is functionally `/agents/submit` +
`/agents/{id}/status` plus *streaming*. AIOS doesn't have streaming yet;
Stellar does. That's a forward-direction migration: AIOS gains streaming,
not the other way around.

## 5.9 Feature flags

Granular flags can be toggled per deployment:

| Flag | Default | Purpose |
|------|---------|---------|
| `--enable-references`         | on  | include full references in answers |
| `--enable-log`                | on  | EB Labs logging (Langfuse) |
| `--enable-user-guide`         | on  | user guide features |
| `--enable-expected-output`    | on  | expected output validation |
| `--enable-visualization`      | off | post-process to visualisations |
| `--enable-builtin-mcp`        | off | built-in MCP toolkits (BPS, SQL, Python) |
| `--enable-long-term-memory`   | off | long-term memory features |

Notable: long-term memory exists but is **opt-in and limited**. Compare
AIOS's `auto_extract` / `auto_inject` which are first-class memory ops.

## 5.10 Deployment shape

`docker-compose.yaml`:

| Service | Port | Role |
|---------|------|------|
| `whatsapp-svc-stellar-next-ai-assistant`     | —    | WhatsApp consumer |
| `whatsapp-svc-stellar-next-ai-assistant-api` | 8093 | REST API |
| `whatsapp-svc-stellar-next-operasi-ketupat-api` | 8095 | Custom pipeline API |

Three services for one product, sharing a codebase. `restart.sh` rebuilds
all three.

## 5.11 Strengths to preserve in any migration

Before listing gaps in the next doc, it's worth fixing what Stellar already
does well:

1. **SSE streaming with reconnection.** Production-grade. AIOS doesn't have
   this.
2. **Per-deployment config service.** External config-by-name is a real
   operational win.
3. **Skill packaging tools.** `skill-creator/` is a usable contract for
   "what is a skill". AIOS's tool registry has no equivalent of `SKILL.md`.
4. **Tier-aware execution.** `--default-tier` and per-user tiers enable
   business-model alignment.
5. **WhatsApp-first integration.** The Redis-in / Kafka-out shape is
   deliberately decoupled and we should keep it.
6. **Docker sandbox.** Heavier than AIOS `virtual_env/` and we'll keep it.

These become non-negotiables in doc 07.

## 5.12 The shape of "Stellar AIOS"

Stellar today is **one application** with skills + tools + agents bolted in.
The next docs argue for restructuring it as **a kernel + a fleet of
agents**, where:

- the kernel owns LLM routing, memory, storage, scheduling, tools
- agents become small, registerable, and tree-organised
- the SSE / WhatsApp / REST entry points become *front-ends* to the kernel
- a management web app is the operator's primary surface
