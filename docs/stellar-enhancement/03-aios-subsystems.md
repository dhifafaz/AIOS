# 03 — Subsystems

This document goes one level deeper into each kernel subsystem. The goal is
that, after reading it, you can predict where in the source tree a given
behavior lives and roughly what it does.

## 3.1 LLM Core (`aios/llm_core/`)

| File | Size | Role |
|------|------|------|
| `adapter.py` | 53 KB | `LLMAdapter` — provider-agnostic chat / tool-call frontend |
| `routing.py` | 19 KB | `RouterStrategy` (Sequential, Smart) |
| `local.py` | 11 KB | `HfLocalBackend` for HuggingFace / local models |
| `utils.py` | 13 KB | Tool-call encoding/decoding (LiteLLM + native) |

`LLMAdapter` accepts a list of model configs and a routing strategy:

```python
class LLMAdapter:
    def __init__(self, llm_configs, routing_strategy=RouterStrategy.Sequential):
        # supports: openai, anthropic, deepseek, gemini, groq, ollama, vllm, huggingface
```

**Routing strategies**
- `Sequential` — try the first model; on rate-limit / error, fall through
  to the next. Predictable, used as default.
- `Smart` — an availability-aware selector that picks based on observed
  latency / success rate. Good for heterogeneous fleets.

**Tool calls.** `utils.py` normalises the two main shapes (LiteLLM's standard
JSON tool-call envelopes vs. raw HuggingFace text-extracted tool calls) into
a single internal form. This is what lets the same agent code work whether
it's hitting Claude or a local Llama.

**Why this matters for Stellar.** Stellar today runs through OpenRouter and
keeps a separate `source/llm_configs/*.yaml` per provider. Migrating to
`LLMAdapter` collapses that to one configured fleet with automatic fallback.

## 3.2 Scheduler (`aios/scheduler/`)

| File | Role |
|------|------|
| `base.py` | `BaseScheduler` abstract |
| `fifo_scheduler.py` | First-in / first-out, default |
| `rr_scheduler.py` | Round-robin with time-slicing (uses `SimpleContextManager`) |

Each scheduler spins up **one thread per resource type** (LLM, Memory,
Storage, Tool). The thread loops on `queue.get(...)` and dispatches to the
matching manager.

**FIFO**

```python
class FIFOScheduler(BaseScheduler):
    def process_llm_requests(self):
        # Dequeue → call LLMAdapter.address_request → write response back to syscall
        ...
    def process_memory_requests(self):
        # Same pattern with MemoryManager
        ...
```

**Round-Robin**. RR is what makes time-slicing possible. When an LLM call
exceeds a configured `time_limit`, the scheduler asks
`SimpleContextManager.save_context(...)` to checkpoint generation state,
re-queues the syscall, and processes the next one. A later slice resumes via
`load_context(pid, model)`.

This is unusual for a chat backend and is the AIOS analogue of preemptive
multitasking: it prevents one 90-second deep-research call from blocking 50
two-second WhatsApp replies.

## 3.3 Memory (`aios/memory/`)

| File | Role |
|------|------|
| `base.py` | `BaseMemoryManager` (interface + privacy filter) |
| `manager.py` | `MemoryManager` — picks provider, dispatches ops |
| `context_injector.py` | Auto-inject relevant memories before LLM calls |
| `conversation_extractor.py` | Auto-extract memories from conversation turns |
| `providers/in_house.py` | Local ChromaDB / Qdrant backend |
| `providers/mem0.py` | Mem0 (cloud) integration |
| `providers/zep.py` | Zep Cloud graph integration |

**Memory ops.** Four verbs only: `add_memory`, `retrieve_memory`,
`update_memory`, `remove_memory`.

**Cross-agent privacy filter.** From `base.py`:

```python
def _apply_sharing_filter(candidates, agent_name, user_id, sharing_policy, get_metadata):
    # Memory authored by another agent only flows back if sharing_policy == "shared"
```

This is foundational: in a multi-agent Stellar, agents will inevitably learn
things about a user. The default must be that those learnings stay
agent-scoped; opting into sharing is a deliberate act.

**Auto-inject / auto-extract.** Two opt-in switches turn the memory subsystem
from "explicitly called" to "always-on":

- `auto_inject: true` — before any LLM call, top-K relevant memories are
  prepended to the prompt by `ContextInjector`.
- `auto_extract: true` — after each LLM turn, `ConversationExtractor` writes
  durable memories.

For a multi-tenant WhatsApp deployment this is the single biggest UX
upgrade Stellar gets from AIOS: persistent personalisation across
conversations *without* skill code knowing.

## 3.4 Storage / LSFS (`aios/storage/`)

LSFS = LLM-based Semantic File System.

| File | Role |
|------|------|
| `storage.py` | `StorageManager` entry point |
| `filesystem/lsfs.py` | LSFS class — semantic file ops |
| `filesystem/vector_db.py` | Vector indexing (ChromaDB / Qdrant) |

The semantic file system supports operations like:
- “Save this as a doc named ‘pricing-q3’” → write + auto-index
- “Find anything we have about pricing for the SE Asia market” → vector
  query, returns ranked file refs
- “Show me what changed in pricing notes in the last week” → uses watchdog
  observer + Redis-backed rollback

LSFS is unusual and Stellar-specific in fit: a lot of Stellar's existing RAG
and document skills (`source/skills/rag`, `docx`, `xlsx`,
`stencil-infographic`) overlap directly with what LSFS already does. A
migration is partly a *consolidation* exercise.

## 3.5 Tool Manager (`aios/tool/`)

| File | Role |
|------|------|
| `manager.py` | `ToolManager` — tool registry + executor |
| `mcp_server.py` | MCP server subprocess wrapper |
| `virtual_env/` | Sandboxed environments per tool |

The flow:

```python
class ToolManager:
    def address_request(self, syscall) -> ToolResponse:
        for call in syscall.query.tool_calls:
            tool = AutoTool.from_preloaded(call["name"])  # cerebrum SDK registry
            result = tool.run(params=call["parameters"])
        return ToolResponse(response_message=result, finished=True)
```

Two interesting layers:

1. **`AutoTool` registry.** Comes from the Cerebrum SDK. Tools are declared
   once and resolved by name everywhere. This is the AIOS analogue of
   Stellar's `source/tools/` — but unified with skills.
2. **MCP server.** Spawned as a subprocess; reachable from agents that need
   computer-use, browser automation, or other heavy tools that don't fit
   in-process.

**`virtual_env/`** is the sandboxing layer — per-tool virtual environments
that prevent a faulty tool from corrupting the kernel's Python env. Stellar
already has a Docker sandbox; AIOS's `virtual_env` is the lighter, in-process
counterpart.

## 3.6 Syscall layer (`aios/syscall/`)

| File | Role |
|------|------|
| `__init__.py` | `useSysCall` factory — returns `(execute_request, SysCallWrapper, syscall_executor)` |
| `syscall.py` | `SyscallExecutor` and the `Syscall` thread base class |
| `factory.py` | `create_syscall(agent_name, query)` — picks the right syscall type from the query |
| `llm.py` / `memory.py` / `storage.py` / `tool.py` | One concrete `*Syscall` class per resource type |
| `schema.py` | Pydantic models shared across types |
| `types/` | Type aliases used by the rest of the kernel |

The pattern of all four syscall classes is the same:

```python
class LLMSyscall(Thread):
    def run(self):
        # Wait for response (set by scheduler-side worker)
        self._response = wait_for(self._response_event)
```

The scheduler-side worker fills `self._response` and signals the event;
`syscall.join()` returns; the agent thread resumes.

## 3.7 Context Manager (`aios/context/`)

| File | Role |
|------|------|
| `simple_context.py` | `SimpleContextManager.save_context / load_context` |

Pairs with the Round-Robin scheduler. `save_context` snapshots the LLM
generation state (current token stream, tool-call partials, message history
deltas) keyed by `pid`; `load_context` restores it. Without this, RR
time-slicing can't work because resuming a half-generated reply needs the
provider-specific state.

Stellar today doesn't have anything like this. It's optional but valuable
once concurrent load gets high.

## 3.8 Hooks (`aios/hooks/`)

This is the AIOS DI pattern. There are four directories:

- `modules/` — initializers (`useCore`, `useMemoryManager`, ...). One per
  subsystem. They return ready-to-use objects.
- `stores/` — global mutable state: `_global.py` for the four request
  queues, `processes.py` for the agent process table, `queue.py` for queue
  helper utilities.
- `types/` — Pydantic param models for the hook calls
  (`AgentSubmitDeclaration`, `FactoryParams`, ...).
- `utils/` — `validate.py` decorator, misc.

The whole kernel could in principle be re-wired by swapping out the modules.
That's the same property we want for Stellar so each agent vertical
(`legal_intelligence`, `media_intelligence`, ...) becomes a hookable
component, not a hard import.

## 3.9 Subsystem map for fast navigation

```
aios/
├── llm_core/        # 3.1  Provider-agnostic LLM frontend, routing, tool-call decoding
├── scheduler/       # 3.2  FIFO / RR dispatchers
├── memory/          # 3.3  Semantic memory + auto-inject/extract + privacy
│   └── providers/         in-house | mem0 | zep
├── storage/         # 3.4  LSFS semantic file system
│   └── filesystem/        LSFS class + vector DB indexer
├── tool/            # 3.5  ToolManager + MCP server + virtual_env sandbox
│   └── virtual_env/       per-tool env controllers
├── syscall/         # 3.6  Syscall executor + 4 syscall classes + factory
│   └── types/
├── context/         # 3.7  Save / restore LLM generation state for RR
├── hooks/           # 3.8  DI: modules, stores, types, utils
├── config/          # 2.7  YAML config + ConfigManager singleton
├── terminal/        # CLI shell over LSFS
└── utils/           # logger, ID generator, command helpers
```

Doc 04 covers how a concrete agent moves through this machinery.
