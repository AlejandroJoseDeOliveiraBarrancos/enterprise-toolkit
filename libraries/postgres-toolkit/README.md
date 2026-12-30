# postgres-toolkit

Recurring database reliability and performance patterns, extracted into reusable components.

**Project 11** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when a service loads large volumes of data, runs background jobs from PostgreSQL, or must publish events reliably alongside its own writes.

**This is not an ORM.** It addresses recurring operational problems and works alongside existing data access code.

**Technologies:** PostgreSQL, psycopg or SQLAlchemy, Alembic, pgvector where needed, k6 or Python load-testing tools.

## How it works

The Transactional Outbox stores a business change and its event in one transaction. Workers then claim and deliver events separately, so a crash cannot lose an event.

```mermaid
flowchart LR
    subgraph tx["One transaction"]
        direction TB
        change["Business change"]
        event["Outbox event"]
    end
    tx -->|"commit"| outbox[("Outbox table")]
    tx -.->|"failure"| rollback["Both rolled back"]
    outbox --> claim["One worker claims event"]
    claim --> deliver["Deliver event"]
    deliver -->|"success"| done["Mark as delivered"]
    deliver -.->|"crash or failure"| outbox
```

An event may be delivered more than once after a crash, so its consumers must be idempotent.

## Capabilities

- Database connectivity
- Bulk ingestion
- Transaction helpers
- Idempotent operations
- Transactional Outbox
- Reliable background job claiming
- Query performance benchmarking

For short-lived coordination that does not need durable storage, see [`redis-toolkit`](../redis-toolkit/README.md).

## Acceptance criteria

- [ ] At least one million real dataset rows are ingested in a reproducible benchmark.
- [ ] Reprocessing the same input does not introduce duplicates.
- [ ] Concurrent workers cannot simultaneously claim the same active job.
- [ ] Failed transactions roll back correctly.
- [ ] Outbox recovery is tested under simulated failures.
- [ ] Before-and-after query plans demonstrate the effect of optimization.
- [ ] Throughput and latency results include hardware and dataset characteristics.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
