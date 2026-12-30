# redis-toolkit

Server-side Lua scripts, with typed Python interfaces, that solve common concurrency and coordination problems across backend services.

**Project 5** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when several processes share a limit, a budget or a short-lived claim, and checking it and then updating it in separate steps would let two of them succeed at once.

**Technologies:** Redis, Lua, Python.

## How it works

Redis runs each script atomically relative to other Redis operations, so a script can check and update several values without interference.

```mermaid
flowchart TB
    a["Python service A"] --> toolkit
    b["Python service B"] --> toolkit
    agent["Agent Runtime"] --> toolkit
    toolkit["Redis Lua Toolkit<br/>typed Python interfaces"] -->|"runs atomic script"| redis[("Redis")]
    redis --> limits["Rate limits"]
    redis --> budgets["Execution budgets"]
    redis --> keys["Idempotency reservations"]
```

## Scripts

| Script | Purpose | Where to use it |
|---|---|---|
| `rate_limit.lua` | Atomic API rate limiting | [API Foundation](../api-foundation/README.md) |
| `reserve_budget.lua` | Reserve an agent's execution or token budget | [Agent Runtime](../agent-runtime/README.md) |
| `idempotency.lua` | Atomic reservation of idempotency keys | MCP tools, RPA |
| `claim_job.lua` | Coordinate temporary job claims | [Data Pipelines](../../data/README.md) |
| `quota.lua` | Manage concurrent resource quotas | [AI Runtime](../ai-runtime/README.md) |
| `circuit_breaker.lua` | Coordinate shared circuit-breaker state | External API integrations |

Those packages must still work without Redis. They use this toolkit through optional adapters.

## Limits

- **Redis is not the system of record.** PostgreSQL remains the authoritative database for financial transactions.
- **Atomic is not exactly-once.** A script cannot guarantee that work in an external system happens only once.
- **Scripts must stay short.** A running script blocks other activity on the server.
- **Claims here are temporary.** For durable jobs, and for idempotency that must survive the loss of Redis data, use [`postgres-toolkit`](../postgres-toolkit/README.md).

## Acceptance criteria

- [ ] At least four reusable Lua scripts are provided.
- [ ] Each script has a typed Python interface.
- [ ] Concurrent BDD scenarios demonstrate atomic behavior against a real Redis server.
- [ ] Benchmarks measure throughput and latency.
- [ ] Expiration policies are configurable.
- [ ] Multi-key scripts are compatible with Redis Cluster where applicable.
- [ ] Scripts contain no client-specific logic.
- [ ] Recovery behavior is clear when Redis is unavailable.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.

## Folders

| Folder | Contents |
|---|---|
| `scripts/` | Lua scripts |
| `adapters/` | Python interfaces and integrations with other packages |
