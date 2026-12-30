# Enterprise Toolkit

A monorepo of independently installable libraries, deployable services, infrastructure modules and reference applications for building AI-enabled enterprise software.

Each component is useful on its own: a project can adopt one of them without taking the rest. The core knows nothing about any industry; business rules stay in the applications that consume it.

> **Status: planning.** This repository currently contains structure and specifications only. No package has been implemented or released. Progress is tracked in the [roadmap](docs/roadmap/README.md#progress-tracker).

## Components

| Component | Responsibility |
|---|---|
| [`ai-runtime`](libraries/ai-runtime/README.md) | Standardized model invocation, fallbacks and structured outputs |
| [`ai-evals`](libraries/ai-evals/README.md) | Evaluation of AI accuracy, extraction, responses, tools, costs and regressions |
| [`telemetry`](libraries/telemetry/README.md) | Distributed tracing, LLM monitoring and standardized instrumentation |
| [`redis-toolkit`](libraries/redis-toolkit/README.md) | Atomic rate limits, budgets, quotas and claims shared between processes |
| [`knowledge-engine`](libraries/knowledge-engine/README.md) | Document indexing, retrieval, embeddings and reranking |
| [`tool-registry`](libraries/tool-registry/README.md) | Registration, validation, authorization and exposure of tools |
| [`agent-runtime`](libraries/agent-runtime/README.md) | Stateful workflows, checkpoints, execution budgets and human approval |
| [`document-engine`](libraries/document-engine/README.md) | Validated data turned into professional PDF, HTML and DOCX documents |
| [`api-foundation`](libraries/api-foundation/README.md) | Error handling, validation, middleware, API conventions and request context |
| [`postgres-toolkit`](libraries/postgres-toolkit/README.md) | Database connectivity, transactions, bulk ingestion and reliable job processing |
| [`aws-infrastructure`](infrastructure/terraform/README.md) | Reusable cloud infrastructure modules |
| [`data-pipelines`](data/README.md) | Incremental ingestion, transformations and data validation |

Supporting areas:

| Area | Contents |
|---|---|
| [Reference applications](examples/README.md) | Healthcare, factoring and finance demos that prove the components are reusable |
| [Templates](templates/README.md) | Starting points for new services and pipelines |
| [Benchmarks](benchmarks/README.md) | Reproducible performance and quality measurements |
| [Specifications](specifications/README.md) | Executable BDD scenarios, including those that span packages |
| [Agency](agency/README.md) | The AI engineering team that helps build this repository: skills, guardrails, hooks and evals |
| [Documentation](docs/README.md) | Architecture, standards, roadmap and decisions |

## Where to start

| If you want to… | Read |
|---|---|
| Understand why the toolkit exists | [Vision](docs/vision.md) |
| See how the pieces fit together | [Architecture overview](docs/architecture/overview.md) |
| Decide whether code belongs in a library or an application | [Domain independence](docs/architecture/domain-independence.md) |
| Know what gets built, and when | [Roadmap](docs/roadmap/README.md) |
| See how correctness and resilience are tested | [Engineering practices](docs/engineering/engineering-practices.md) |
| Know when a package is good enough to release | [Quality standards](docs/engineering/quality-standards.md) |
