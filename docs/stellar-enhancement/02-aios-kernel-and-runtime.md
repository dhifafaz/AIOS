# 02 — Kernel and Runtime

This document maps the AIOS kernel HTTP surface and the in-process plumbing
that sits behind it. Every claim is grounded in `runtime/launch.py` and the
code under `aios/`.

## 2.1 The runtime entry point

The kernel is a single FastAPI app:

- `runtime/launch.py` (~28 KB) — all routes, initialization, lifecycle
- `runtime/launch_kernel.sh` — `uvicorn runtime.launch:app --host 0.0.0.0 --port 8000`
- `runtime/run_terminal.py` — natural-language CLI shell over LSFS

### Boot sequence

`runtime/launch.py` defines a six-step initialization that runs on first
request (or when `/core/refresh` is POSTed):

```python
def initialize_components() -> dict:
    llms     = initialize_llm_cores(llms_config)               # 1. LLM cores
    storage  = initialize_storage_manager(storage_config)      # 2. Storage / LSFS
    memory   = initialize_memory_manager(memory_config, storage)  # 3. Memory
    tool     = initialize_tool_manager()                       # 4. Tool manager (+MCP)
    scheduler = initialize_scheduler(components, scheduler_config) # 5. Scheduler thread(s)
    factory  = initialize_agent_factory(agent_factory_config)  # 6. Agent factory + thread pool
    return components
```

The result is a global `active_components` dict that every request handler
reaches into. There are exactly four resource managers (LLM, Storage, Memory,
Tool) plus one orchestrator (Scheduler) and one launcher (Factory).

### Globals worth knowing

`runtime/launch.py` opens with:

```python
execute_request, SysCallWrapper, syscall_executor = useSysCall()

active_components = {"llm": None, "storage": None, "memory": None, "tool": None}
selected_llms     = {"llms": []}
```

- `execute_request(agent_name, query)` is **the** in-process syscall entry
  point — used directly by `/query` to short-circuit through the kernel.
- `selected_llms` is a per-server filter that lets a deployment whitelist
  which configured LLMs may actually be used.

## 2.2 HTTP surface

A complete map of routes, derived from `grep -n "^@app\." runtime/launch.py`:

| Method | Path | Purpose | Handler line |
|--------|------|---------|--------------|
| GET  | `/status`                        | Kernel + components alive? | 391 |
| POST | `/user/select/llms`              | Whitelist usable LLMs | 409 |
| GET  | `/user/selected/llms`            | Inspect current whitelist | 421 |
| GET  | `/get/mcp/server`                | Path to MCP server script | 429 |
| POST | `/core/refresh`                  | Reload `config.yaml`, reinit components | 442 |
| GET  | `/core/status`                   | Per-component active/inactive | 462 |
| GET  | `/core/llms/check`               | Verify configured LLMs reachable | 471 |
| GET  | `/core/llms/list`                | List configured models | 478 |
| GET  | `/agents/ps`                     | List processes (via `proc/*.json`) | 545 |
| POST | `/agents/submit`                 | Submit agent → `execution_id` | 572 |
| GET  | `/agents/{execution_id}/status`  | Poll agent result | 616 |
| POST | `/core/cleanup`                  | Shutdown all components | 663 |
| POST | `/query`                         | Issue a syscall (LLM/Memory/Storage/Tool) | 699 |
| POST | `/core/config/update`            | Update API keys / config at runtime | 752 |

Two endpoints carry essentially all the load:

### `POST /agents/submit`

```python
@app.post("/agents/submit")
async def submit_agent(config: AgentSubmit):
    _submit_agent = active_components["factory"]["submit"]
    execution_id = _submit_agent(
        agent_name=config.agent_id,
        task_input=config.agent_config["task"]
    )
    save_agent_process_info(config.agent_id, execution_id, config.agent_config)
    return {"status": "success", "execution_id": execution_id, ...}
```

`save_agent_process_info` writes a JSON file under `proc/` so `/agents/ps`
can list it later. The execution itself runs in a `ThreadPoolExecutor`.

### `POST /query`

This is where every syscall enters when issued *over HTTP* (an in-process
agent uses `useSysCall()` directly). It dispatches by `query_type`:

```python
if request.query_type == "llm":
    query = LLMQuery(llms=..., messages=..., tools=..., action_type=..., ...)
    return await asyncio.to_thread(execute_request, request.agent_name, query)
elif request.query_type == "storage":
    query = StorageQuery(...)
    return execute_request(request.agent_name, query)
elif request.query_type == "tool":
    query = ToolQuery(...)
    return execute_request(request.agent_name, query)
elif request.query_type == "memory":
    query = MemoryQuery(...)
    return execute_request(request.agent_name, query)
```

The `LLMQuery` / `StorageQuery` / `ToolQuery` / `MemoryQuery` Pydantic models
come from the `cerebrum` SDK (`cerebrum.llm.apis`, `cerebrum.memory.apis`,
etc.), which is the agent-side counterpart to AIOS.

Note the `asyncio.to_thread` only on the LLM path — the others are quick
enough to run inline. This is the “drivers run on dedicated threads, request
handler doesn't block the event loop” rule.

## 2.3 The syscall executor

`aios/syscall/syscall.py` (32 KB) contains `SyscallExecutor`. The pattern is
the same for every syscall type:

```python
def _execute_syscall(self, agent_name: str, query) -> Dict:
    syscall = self.create_syscall(agent_name, query)
    syscall.set_status("active")
    global_llm_req_queue_add_message(syscall)   # or memory/storage/tool
    syscall.start()                              # threading.Thread
    syscall.join()                               # block until handler done
    return syscall.get_response()
```

Key properties:

- A syscall is itself a `Thread` subclass; it carries its own response slot.
- The "queue" is a `multiprocessing.Queue`-style FIFO (see
  `aios/hooks/stores/_global.py`).
- `start() / join()` is the moment of suspension: the agent thread parks
  until the scheduler-side worker fills the response.
- Every syscall records timing: `start_time`, `end_time`, `waiting_time`,
  `turnaround_time`. This is the raw material for observability.

## 2.4 The four global queues

`aios/hooks/stores/_global.py` declares one queue per resource type along
with `add_message` / `get_message` helpers:

```
global_llm_req_queue, global_llm_req_queue_get_message,     global_llm_req_queue_add_message
global_memory_req_queue, ..._get_message, ..._add_message
global_storage_req_queue, ..., ...
global_tool_req_queue, ..., ...
```

Why per-type queues?

- LLM and Tool calls are slow (network + provider / sandbox); Memory and
  Storage calls are fast (local). Mixing them in one queue would let one
  slow LLM call starve a snappy memory lookup.
- It gives the scheduler four independent dispatching threads, so a stalled
  provider doesn't pause the rest of the kernel.

## 2.5 The factory hook system

`aios/hooks/modules/*.py` is AIOS's dependency-injection layer. Each module
exposes a `useXxx` factory that returns initialized resources:

| File | Hook | Returns |
|------|------|---------|
| `hooks/modules/llm.py` | `useCore` | `LLMAdapter` |
| `hooks/modules/memory.py` | `useMemoryManager` | `MemoryManager` |
| `hooks/modules/storage.py` | `useStorageManager` | `StorageManager` |
| `hooks/modules/tool.py` | `useToolManager` | `ToolManager` |
| `hooks/modules/scheduler.py` | `fifo_scheduler_nonblock`, `rr_scheduler_nonblock` | scheduler thread starters |
| `hooks/modules/agent.py` | `useFactory` | `(submitAgent, awaitAgentExecution)` |

Combined with `hooks/stores/_global.py` (queues) and
`hooks/stores/processes.py` (`Future` table), this is enough plumbing to run
the whole kernel.

## 2.6 Process state

There are two sources of truth for "what agents are running":

1. **In memory** — `ProcessStore.AGENT_PROCESSES: dict[int, Future]` in
   `aios/hooks/stores/processes.py`. The `Future` is the actual handle.
2. **On disk** — JSON files under `proc/` written by
   `save_agent_process_info`. Survives restarts; populates `/agents/ps`.

This dual store has a known limitation: if the kernel restarts, in-memory
`Future`s are lost but `proc/*.json` linger and become stale. Any management
UI we build will have to reconcile.

## 2.7 Configuration lifecycle

`aios/config/config_manager.py` provides a singleton `config`. Sections:

```yaml
api_keys:                 # provider keys
llms:
  models: [...]           # model-by-model config
  router:
    strategy: "sequential" | "smart"
memory:
  provider: "in-house" | "mem0" | "zep"
  auto_extract: true
  auto_inject: true
  relevance_threshold: 0.7
  max_memory_tokens: 1024
storage:
  root_dir: ./aios_root
  use_vector_db: true
scheduler:
  log_mode: console
agent_factory:
  log_mode: console
  max_workers: 64
```

`/core/refresh` reloads the YAML file and calls `restart_kernel()`, which
re-runs `initialize_components()`. `/core/config/update` does narrow
in-memory edits (e.g., update an API key) and persists with
`config.save_config()`.

## 2.8 What's missing from the runtime (relevant for Stellar)

These are **not** in `runtime/launch.py` today:

- **Streaming.** No SSE, no WebSocket, no chunked LLM responses. `/query`
  returns once. Stellar's existing SSE server (`stellar_sse_v2.py`) is
  ahead of the kernel here; a Stellar-AIOS will have to add a streaming
  syscall variant or a side-channel.
- **Cancellation.** No `/agents/{id}/cancel`. A `Future` can be cancelled in
  Python if it hasn't started, but there's no kernel API for it.
- **Auth & multi-tenancy.** CORS `*`, no user header, no API key header.
- **Lineage.** Agents don't carry a `parent_execution_id`. This is the
  single biggest gap for the Stellar "tree of agents" goal.
- **WebSocket / push.** Polling `/agents/{id}/status` is fine for one client;
  a management UI with hundreds of running agents will want push updates.
- **Tracing / logs over the wire.** Logs go to `stdout`. Langfuse-style
  observability has to be added.

These show up as concrete enhancement items in doc 07.
