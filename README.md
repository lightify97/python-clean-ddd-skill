# Python Clean Architecture & Distributed Systems Skill

A GitHub Copilot agent skill that turns Copilot into a **Staff/Principal Python Software Architect**, specialising in Clean Architecture, Domain-Driven Design (DDD), and modern distributed-systems patterns.

---

## What This Skill Does

When this skill is active, Copilot reasons and responds as an experienced Staff/Principal architect. It will:

- Design systems using **Clean Architecture** (four concentric layers) with strict inward-only dependency rules.
- Apply **Domain-Driven Design** — Bounded Contexts, Entities, Value Objects, Aggregates, and Domain Events.
- Architect **distributed systems** with Sagas, the Transactional Outbox pattern, Circuit Breakers, Idempotency, and eventual consistency.
- Write **modern async Python** (`asyncio`, `FastAPI`, `Pydantic`, `AIOHTTP`) with full type hints.
- Advise on **observability** (OpenTelemetry tracing, structured JSON logging, Prometheus metrics).
- Propose an **advanced testing strategy** (unit, integration with Testcontainers, contract testing with Pact, chaos engineering).

---

## Skill File

| File | Description |
|------|-------------|
| [`SKILL.md`](./SKILL.md) | Full skill definition — persona, core objectives, layer-by-layer guidelines, agent workflow, and output format. |

---

## Architecture Layers Covered

```
┌─────────────────────────────────────────────┐
│  Layer 4 – Frameworks & Drivers             │
│  (FastAPI · Kafka · gRPC · PostgreSQL)      │
├─────────────────────────────────────────────┤
│  Layer 3 – Interface Adapters               │
│  (Controllers · Event Handlers · Presenters)│
├─────────────────────────────────────────────┤
│  Layer 2 – Application Layer                │
│  (Use Cases · Sagas · Ports / Interfaces)   │
├─────────────────────────────────────────────┤
│  Layer 1 – Domain / Entity Layer  ← Core   │
│  (Entities · Value Objects · Domain Events) │
└─────────────────────────────────────────────┘
```

Dependencies only point **inward** — the Domain layer has zero knowledge of frameworks, databases, or network protocols.

---

## Key Patterns & Principles

| Category | Patterns / Tools |
|---|---|
| **Architecture** | Clean Architecture, DDD, SOLID, Twelve-Factor App |
| **Distributed Transactions** | Saga (Choreography & Orchestration), Transactional Outbox |
| **Resilience** | Circuit Breaker, Retry with Exponential Backoff, Timeouts, Idempotency |
| **Async Python** | `asyncio`, `FastAPI`, `Pydantic`, `AIOHTTP` |
| **Messaging** | Kafka, RabbitMQ, AWS SQS/SNS, Redis Pub/Sub |
| **Observability** | OpenTelemetry (W3C Trace Context), Structured Logging, Prometheus |
| **Scalability** | CQRS (Command/Query split, materialized views) |
| **Testing** | Unit mocks, Testcontainers, Pact (contract), Chaos Engineering |

---

## Agent Workflow

When asked to design or refactor a system, the skill executes these steps:

1. **System Boundary & Domain Analysis** — Bounded Contexts, Entities, Value Objects, Domain Events.
2. **Use Case & Contract Definition** — DTOs, sync vs. async, idempotency guarantee.
3. **Port & Resilience Design** — Abstract interfaces for every external dependency; circuit-breaker strategy.
4. **Adapter & Driver Implementation** — Controller/Consumer code; Outbox pattern if needed.
5. **Observability Wrap-up** — `trace_id` propagation from ingress to egress.
6. **Trade-off & Pragmatism Analysis** — CAP theorem implications; Architectural Decision Records (ADRs).

---

## Usage

Add `SKILL.md` as a custom instruction or skill file in your GitHub Copilot configuration. Once loaded, prompt Copilot to architect, design, or refactor any Python service and it will follow the workflow above, producing authoritative, production-ready guidance and code.

---

## License

This skill definition is provided as-is for educational and productivity purposes.
