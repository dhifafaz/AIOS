# 01 — AIOS Overview

## What AIOS is

AIOS positions itself as an **operating system for AI agents**. Rather than
each agent reinventing scheduling, memory, tool plumbing, and provider routing
on its own, AIOS embeds an LLM at the center of a kernel that:

- multiplexes a finite pool of LLM connections across many concurrent agents
- gives every agent a uniform **syscall API** for LLM calls, memory ops,
  storage ops, and tool calls
- offers **pluggable backends** for memory (in-house, Mem0, Zep), LLMs
  (OpenAI/Anthropic/Gemini/Groq/Ollama/vLLM/HF), and storage (LSFS over
  ChromaDB or Qdrant)
- runs agents in isolated execution units (today: threads in a pool) with a
  process-style ID and a status endpoint
- is reachable as a single FastAPI server on `:8000`

This doc gives the conceptual picture; the next docs drill into the code.

## The mental model: agents as processes, kernel as resource manager

Borrowed almost verbatim from a classical OS:

| Classical OS concept | AIOS equivalent | Where it lives |
|----------------------|-----------------|----------------|
| Process | Submitted agent (with PID) | `aios/hooks/modules/agent.py` (`useFactory`) |
| Process table | `ProcessStore` of `Future`s | `aios/hooks/stores/processes.py` |
| Syscall interface | `SyscallExecutor` + 4 syscall types | `aios/syscall/syscall.py` |
| Scheduler | FIFO / Round-Robin schedulers | `aios/scheduler/{fifo,rr}_scheduler.py` |
| Drivers / device files | Memory, Storage, Tool, LLM managers | `aios/{memory,storage,tool,llm_core}/` |
| Kernel entry / init | FastAPI `runtime/launch.py` | `runtime/launch.py` |
| Shell | Terminal UI / curl against the kernel | `aios/terminal/`, `runtime/run_terminal.py` |
| Init config | `aios/config/config.yaml` | `aios/config/config_manager.py` |

An agent doesn't talk to OpenAI directly, doesn't open files directly, doesn't
import a vector DB directly. It calls a syscall; the kernel decides the
backend, queues the request, applies a scheduling policy, and returns a
response.

## The four syscall types

Every agent–kernel interaction reduces to one of:

1. **`LLMQuery`** — chat-completion, possibly with tools, streaming, and
   structured output. Routed through `LLMAdapter` with sequential or smart
   routing.
2. **`MemorySyscall`** — `add_memory`, `retrieve_memory`, `update_memory`,
   `remove_memory`. Backend selected per `config.yaml` (`in-house` /
   `mem0` / `zep`).
3. **`StorageSyscall`** — semantic file ops on LSFS. Reads/writes are
   indexed in a vector DB so an agent can ask “find the meeting notes about
   pricing” instead of a path.
4. **`ToolSyscall`** — invoke a registered tool by name with parameters. The
   ToolManager owns an MCP server subprocess and a registry of preloaded
   `AutoTool`s from the Cerebrum SDK.

These four cover the entire surface area between any agent and the kernel.
That is the central design bet of AIOS: if it isn't a syscall, an agent
shouldn't be doing it.

## Concurrency: per-resource queues, dedicated threads

For each resource type, AIOS keeps:

- a **global request queue** (`aios/hooks/stores/_global.py`)
- a **dedicated processing thread** owned by the scheduler

Agents enqueue a syscall, block on it, and the appropriate scheduler thread
dequeues and dispatches to the right manager. The four resource queues run in
parallel; within a queue, requests are serialised (FIFO) or time-sliced
(Round-Robin with `SimpleContextManager` saving and restoring LLM state).

Concretely the queues are:

```python
# aios/hooks/stores/_global.py
global_llm_req_queue, global_llm_req_queue_add_message, ...
global_memory_req_queue, ...
global_storage_req_queue, ...
global_tool_req_queue, ...
```

This is the AIOS answer to *“what happens when 200 WhatsApp users hit Stellar
in the same second?”* — they all become syscalls in the LLM queue; the
scheduler batches them across configured LLM instances; no agent code changes.

## Pluggable everything

The kernel is intentionally thin. The interesting behavior lives in
**providers** chosen by config:

```yaml
# aios/config/config.yaml.example (excerpt)
llms:
  models: [{ name, backend, hostname, max_gpu_memory, ... }]
  router: { strategy: "sequential" | "smart" }
memory:
  provider: "in-house" | "mem0" | "zep"
  auto_extract: true
  auto_inject: true
storage:
  root_dir: ./aios_root
  use_vector_db: true
scheduler:
  log_mode: console
agent_factory:
  max_workers: 64
```

A new memory backend = new file in `aios/memory/providers/`. A new tool =
new entry in the AutoTool registry. A new LLM provider = LiteLLM already
covers most; locals go through `HfLocalBackend`.

## How an agent is run end-to-end

1. Client `POST /agents/submit` with `{agent_id: "openagi/ReActAgent",
   task: "..."}` → kernel returns a numeric `execution_id`.
2. `useFactory` downloads the agent from `https://app.aios.foundation` if
   needed (`AgentManager.download_agent`), instantiates it, and submits
   `run_agent` to a `ThreadPoolExecutor`.
3. Inside `run_agent`, the agent uses `useSysCall()` to send syscalls to the
   kernel. Each syscall enqueues, blocks, and returns a response.
4. The schedulers (FIFO by default, RR if context manager is on) dispatch
   queued syscalls to LLM/Memory/Storage/Tool managers.
5. On completion, the `Future` carries the result. Clients poll
   `GET /agents/{execution_id}/status` until it transitions to a terminal
   state.

## What AIOS deliberately is *not* (yet)

These gaps matter when planning Stellar's migration:

- **No native streaming over HTTP.** `/query` returns when the syscall
  finishes. There is no SSE / WebSocket layer in `runtime/launch.py`. Stellar
  already has SSE (`stellar_sse_v2.py`) and will need to keep that pattern;
  AIOS-style streaming is a feature we'll have to *add* on top of the kernel.
- **No auth.** CORS allows everyone; there's no user model, no API keys, no
  RBAC. Production-grade Stellar will have to add this layer.
- **No parent/child agent tree.** Agents are spawned flat. Nothing prevents
  agent A from POSTing `/agents/submit` to spawn agent B, but the kernel
  doesn't *know* B is a child of A. Stellar's "parent → child → grandchild"
  vision needs explicit lineage tracking.
- **No "agent-builds-agent" path.** The Cerebrum hub
  (`https://app.aios.foundation`) is the source of truth for agent code.
  Spawning a brand-new agent at runtime requires a publish step. Stellar's
  AI Builder will need a *local agent registry* that bypasses the hub.
- **No web UI.** The Terminal CLI is the only first-party interface. We will
  build the management web app from scratch.
- **Rust port is a scaffold.** `aios-rs/` exists but is not yet
  feature-bearing. Treat it as future-only for planning purposes.

## Why this design is a good fit for Stellar

Stellar today is a fleet of 11 hand-written agents and 16+ skills, all glued
together by `eb_labs.Agent`. The pain points it will hit — and that AIOS's
shape directly addresses — are:

- **LLM provider sprawl.** Multiple keys, multiple models, manual fallback.
  → AIOS `LLMAdapter` with router strategies.
- **Scheduling hot-spots.** 200 users on the same WhatsApp number all
  contend for the same OpenRouter capacity. → AIOS scheduler with batching
  per LLM instance.
- **Skill / tool fragmentation.** `source/skills/*` and `source/tools/*` are
  two parallel taxonomies. → AIOS unifies under tool syscalls + AutoTool.
- **No first-class memory.** Stellar uses Redis for sessions, but
  cross-conversation semantic memory is bolted on per-skill (RAG, history,
  knowledge-graph). → AIOS Memory Manager with auto-inject /
  auto-extract.
- **Static agent roster.** Adding a new vertical means a new file under
  `source/agents/`. → AIOS `AgentManager` + (future) AI Builder enables
  runtime agent definition.

The next document opens up the kernel itself.
