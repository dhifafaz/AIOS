# 04 — Agents and Lifecycle

This document explains how AIOS conceives an "agent": where its code comes
from, how it's instantiated, how it talks to the kernel, how multiple agents
coexist, and where the seams are if we want **agents to spawn agents**.

## 4.1 What is an agent in AIOS?

An AIOS agent is a Python class loaded by the **Cerebrum agent manager**
from the AIOS Hub (`https://app.aios.foundation`) and run inside a worker
thread on the kernel side. It carries a name like `openagi/ReActAgent` —
`"<author>/<name>"` is the on-hub identifier; an optional `@version` suffix
pins a release.

Concretely, in `aios/hooks/modules/agent.py`:

```python
from cerebrum.manager.agent import AgentManager

@validate(FactoryParams)
def useFactory(params: FactoryParams):
    thread_pool = ThreadPoolExecutor(max_workers=params.max_workers)
    manager = AgentManager('https://app.aios.foundation')
    send_request, _, _ = useSysCall()

    @validate(AgentSubmitDeclaration)
    def submitAgent(declaration_params: AgentSubmitDeclaration) -> int:
        def run_agent(agent_name: str, task):
            author, name, version = manager.download_agent(agent_name)
            agent_class, config = manager.load_agent(author, name, version)
            agent = agent_class(agent_name)
            return agent.run(task)
        future = thread_pool.submit(run_agent, agent_name, task_input)
        process_id = randint(100000, 999999)
        ProcessStore.addProcess(future, process_id)
        return process_id

    return submitAgent, awaitAgentExecution
```

That is the entire mechanism: **download → load → instantiate → submit to
thread pool**. There is no agent base class enforced by AIOS itself — the
contract is "the loaded class has a `run(task)` method".

## 4.2 How an agent talks to the kernel

Inside `run`, an agent uses Cerebrum's API mirrors:

```python
from cerebrum.llm.apis import LLMQuery
from cerebrum.memory.apis import MemoryQuery
from cerebrum.storage.apis import StorageQuery
from cerebrum.tool.apis import ToolQuery
```

When invoked in-process (kernel-side), they go through
`useSysCall()` → `execute_request(agent_name, query)` →
`SyscallExecutor._execute_syscall` → global queue → scheduler → resource
manager → response back to the syscall thread.

When invoked **out-of-process** (e.g., from a remote agent runner), they
serialize over `POST /query`. Same code path past the queue.

## 4.3 Process model

A submitted agent is a `Future` in a single shared `ThreadPoolExecutor`
(default `max_workers=64`, set in `agent_factory.max_workers` of
`config.yaml`).

Two views of "all running agents":

| View | Source | Use |
|------|--------|-----|
| Live | `ProcessStore.AGENT_PROCESSES: dict[int, Future]` (`hooks/stores/processes.py`) | runtime polling, cancellation |
| Persistent | `proc/<execution_id>.json` (written by `save_agent_process_info`) | `/agents/ps`, surviving restarts |

The mismatch between these two stores is a known limitation: after a kernel
restart, `proc/*.json` lingers but the corresponding `Future`s are gone. Any
manager UI must reconcile by treating "no `Future` and not marked completed"
as "orphaned".

`/agents/{execution_id}/status` resolves the `Future`:
- not done → `{"status": "running"}`
- done → `{"status": "completed", "result": ...}` and the disk record is
  updated to `completed`.

## 4.4 Inputs and outputs at submission time

The submission model is `AgentSubmit` in `runtime/launch.py`:

```python
class AgentSubmit(BaseModel):
    agent_id: str             # e.g., "openagi/ReActAgent"
    agent_config: dict        # contains "task" plus arbitrary per-agent params
```

`agent_config["task"]` is passed straight into `agent.run(task)`. Anything
else is up to the agent class to interpret. There is no schema for "tools
allowed", "memory namespace", "max tokens" — those are agent-internal.

This will need to grow for Stellar (we want explicit `parent_execution_id`,
`session_id`, `bot_number`, `user_tier`, etc.).

## 4.5 Multi-agent coordination

AIOS today supports **concurrent execution** of multiple agents but does
**not** model coordination between them. Specifically:

- Many agents can run simultaneously (limited by `ThreadPoolExecutor`
  capacity and by the per-resource queues).
- They share the same LLM cores, memory, storage, and tools — fairness is
  the scheduler's job (FIFO or RR).
- Cross-agent memory is filtered by privacy policy (`shared` vs default).
- There is **no parent-child relationship** stored anywhere. An agent that
  POSTs `/agents/submit` from inside its own `run()` will spawn another
  top-level agent; the kernel doesn't know they're related.

This is the single most important gap for the Stellar vision. To get
"parent → child → grandchild" we need to:

1. Add `parent_execution_id: Optional[int]` to `AgentSubmit`.
2. Persist it in `proc/<execution_id>.json` and a kernel-side index
   (`children_of[parent_id] -> set[int]`).
3. Surface the tree at `/agents/tree/{root_id}` for the management UI.
4. Add a syscall variant — `AgentSpawnSyscall` — so an agent can spawn a
   child without leaving the kernel.

Doc 07 specifies the changes.

## 4.6 The "agent-builds-agent" path (does not exist yet)

For a **Builder agent** to author a brand-new agent at runtime, three
things need to be true:

1. The kernel can load an agent **from a local source**, not only from
   `https://app.aios.foundation`. Today `AgentManager.download_agent`
   always goes to the hub.
2. There is an **agent registry** local to the deployment (a SQLite or
   filesystem catalog) so the Builder can `INSERT` and the Factory can
   `SELECT`.
3. The Factory can resolve `agent_name` against either source: hub first or
   local first, configurable.

The good news: `cerebrum.manager.agent.AgentManager` is replaceable. We can
subclass it with a `LocalAgentManager` that:

- looks up `<author>/<name>` in a local registry first,
- only falls through to the hub if not found,
- has an `add_agent(...)` method exposed via a kernel endpoint
  `POST /agents/registry`.

The Builder agent then becomes just another agent that emits agent code +
calls `POST /agents/registry`. We don't change the kernel core; we change
the loader.

## 4.7 Lifecycle in one diagram

```
Client                Kernel                 Factory                 Pool                  Agent class
  │  POST /submit       │                       │                      │                       │
  │ ──────────────────► │                       │                      │                       │
  │                     │  submit(agent_id, …)  │                      │                       │
  │                     │ ────────────────────► │                      │                       │
  │                     │                       │ download + load      │                       │
  │                     │                       │ thread_pool.submit ─►│                       │
  │  202 + execution_id │                       │                      │  agent_class(name)    │
  │ ◄──────────────────                         │                      │ ────────────────────► │
  │                     │                       │                      │  agent.run(task)      │
  │                     │                       │                      │                       │ ── LLM syscall ─┐
  │                     │ ◄───────── enqueue LLMSyscall ──────────────────────────────────── ──┘                  │
  │                     │  Scheduler thread picks up,                                                              │
  │                     │  LLMAdapter routes to provider, response written back                                    │
  │                     │ ──────────► syscall.join unblocks ────────────────────────────────► (agent continues)   │
  │  GET /status        │                       │                      │                       │                  │
  │ ──────────────────► │ check Future          │                      │                       │                  │
  │  {running}          │                       │                      │                       │                  │
  │ ◄──────────────────                                                                                            │
  │                     │                       │                      │                       │ returns result   │
  │                     │  Future done ◄──────────────────────────────────────────────────────                     │
  │  GET /status        │                       │                      │                       │                  │
  │ ──────────────────► │                       │                      │                       │                  │
  │  {completed,result} │                       │                      │                       │                  │
  │ ◄──────────────────                                                                                            │
```

The upshot for the rest of these docs: the kernel is genuinely simple and
the seams for adding lineage and a local agent registry are clean.
