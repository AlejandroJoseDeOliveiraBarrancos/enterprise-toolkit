# Benchmarks

Reproducible measurements that support the toolkit's performance and quality claims. None have been run yet.

## Planned benchmarks

Targets are defined in each component's acceptance criteria.

| Benchmark | Component |
|---|---|
| Bulk ingestion throughput and latency | [`postgres-toolkit`](../libraries/postgres-toolkit/README.md#acceptance-criteria) |
| Query plans before and after optimization | [`postgres-toolkit`](../libraries/postgres-toolkit/README.md#acceptance-criteria) |
| Lua script throughput and latency | [`redis-toolkit`](../libraries/redis-toolkit/README.md#acceptance-criteria) |
| Large-scale pipeline processing | [`data-pipelines`](../data/README.md#acceptance-criteria) |
| Retrieval recall | [`knowledge-engine`](../libraries/knowledge-engine/README.md#acceptance-criteria) |
| Model and prompt accuracy, latency and cost | [`ai-evals`](../libraries/ai-evals/README.md#acceptance-criteria) |

PostgreSQL, Redis and retrieval benchmarks also act as performance regression gates. See [Engineering practices](../docs/engineering/engineering-practices.md).

## Reporting rules

Every published result states the hardware, the dataset and its size, the package versions, and the command that reproduces it.
