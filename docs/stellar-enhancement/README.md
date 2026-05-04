# Stellar × AIOS — Enhancement Documentation

This folder contains the design notes for evolving the existing **Stellar
NextGen** WhatsApp AI service into an **AIOS-style platform** — a multi-agent
operating system in which agents can be spawned, supervised, and even *built
by other agents*, all behind a single management web app.

The documents are intended to be read in order, but each one is self-contained.

| # | Document | Audience | What it covers |
|---|----------|----------|----------------|
| 01 | [aios-overview.md](./01-aios-overview.md) | Everyone | What AIOS is, why it exists, the kernel mental model |
| 02 | [aios-kernel-and-runtime.md](./02-aios-kernel-and-runtime.md) | Backend engineers | The FastAPI kernel, syscall API, request queues, lifecycle |
| 03 | [aios-subsystems.md](./03-aios-subsystems.md) | Backend engineers | LLM core, Scheduler, Memory, Storage (LSFS), Tool, Context |
| 04 | [aios-agents-lifecycle.md](./04-aios-agents-lifecycle.md) | Agent authors | How agents are loaded, scheduled, isolated, and how they call kernel |
| 05 | [stellar-current-architecture.md](./05-stellar-current-architecture.md) | Stellar team | Snapshot of Stellar NextGen as it exists today |
| 06 | [stellar-vs-aios-gap-analysis.md](./06-stellar-vs-aios-gap-analysis.md) | Architects | Concrete gaps between Stellar today and AIOS-style design |
| 07 | [stellar-enhancement-plan.md](./07-stellar-enhancement-plan.md) | Tech leads | Phased plan to migrate Stellar onto AIOS primitives |
| 08 | [management-webapp-design.md](./08-management-webapp-design.md) | Full-stack | The web app that becomes the operator console |

## Project goal (one paragraph)

Today Stellar is a single-purpose WhatsApp AI service with multiple specialised
agents but a flat, statically-configured agent roster. The end state is a
**Stellar AIOS**: a kernel that owns LLM routing, memory, storage, tools, and
scheduling; a fleet of agents arranged as a *tree* (parent → child →
grandchild) where an **AI Builder agent** can author and register new agents
at runtime; and a **management web app** that is the human interface to the
whole system — observability, agent CRUD, conversation surfaces, builder
prompts, and policy controls. WhatsApp becomes one of several front-ends, not
the system itself.

## How AIOS maps onto Stellar (preview)

```
            ┌──────────────────────────────────────────┐
            │         Management Web App (new)         │
            │   agent tree • runs • memory • builder   │
            └─────────────────┬────────────────────────┘
                              │ REST + SSE/WebSocket
            ┌─────────────────▼────────────────────────┐
            │        Stellar AIOS Kernel (new)         │
            │  /query  /agents/submit  /agents/{id}/…  │
            │  ┌─────────┬──────────┬────────┬──────┐  │
            │  │ LLM core│ Scheduler│ Memory │ Tool │  │
            │  └─────────┴──────────┴────────┴──────┘  │
            │            Storage (LSFS)                │
            └─────────────────┬────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────▼────┐          ┌─────▼─────┐         ┌─────▼──────┐
   │WhatsApp │          │  REST/SSE │         │ AI Builder │
   │consumer │          │  channel  │         │   agent    │
   └─────────┘          └───────────┘         └─────┬──────┘
                                                    │ spawns
                                              ┌─────▼──────┐
                                              │ child agent│
                                              └────────────┘
```

The rest of these documents fill in this picture with code-level detail.
