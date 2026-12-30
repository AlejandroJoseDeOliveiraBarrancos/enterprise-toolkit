# Documentation

## Contents

| Document | Question it answers |
|---|---|
| [Vision](vision.md) | Why build a toolkit, and what does success look like? |
| [Architecture overview](architecture/overview.md) | What are the parts and how do they relate? |
| [Domain independence](architecture/domain-independence.md) | What belongs in a library, and what belongs in an application? |
| [Repository structure](architecture/repository-structure.md) | Where does each thing live, and how is it packaged? |
| [Repository foundation](engineering/repository-foundation.md) | What tooling and release process do all packages share? (Project 1) |
| [Quality standards](engineering/quality-standards.md) | What must every package satisfy? |
| [Engineering practices](engineering/engineering-practices.md) | Which techniques show that the toolkit is correct and resilient? |
| [Roadmap](roadmap/README.md) | What is built, in which order, and how long will it take? |
| [Reuse and adoption](adoption.md) | How do we prove the components are reusable? |
| [Showcase](showcase.md) | What will the public documentation portal contain? |
| [Decisions](decisions/README.md) | Why were significant choices made? |
| [Career strategy](strategy/career-strategy.md) | How does this work support the owner's career? (personal) |
| [References](references.md) | Which external sources and datasets does the project draw on? |

## Where each kind of information lives

Every fact has one home. Other documents link to it instead of repeating it.

| Information | Home |
|---|---|
| Scope, technologies, capabilities and acceptance criteria of a component | That component's README |
| Criteria shared by all packages | [Quality standards](engineering/quality-standards.md) |
| Executable behavior scenarios | [Specifications](../specifications/README.md) |
| Order, effort, phases, dependencies and project status | [Roadmap](roadmap/README.md) |
| Which application uses which component | [Reuse and adoption](adoption.md) |
| Business workflows | The READMEs under [examples](../examples/README.md) |
| Rules and skills for AI assistants | [Agency](../agency/README.md) |
| Rationale for a choice, including rejected alternatives | [Decisions](decisions/README.md) |

## Project specifications

The roadmap has 14 projects. Each is specified in one place:

| # | Project | Specification |
|---:|---|---|
| 1 | Repository and release foundation | [docs/engineering/repository-foundation.md](engineering/repository-foundation.md) |
| 2 | AI Runtime | [libraries/ai-runtime](../libraries/ai-runtime/README.md) |
| 3 | AI Evaluation Framework | [libraries/ai-evals](../libraries/ai-evals/README.md) |
| 4 | Observability Toolkit | [libraries/telemetry](../libraries/telemetry/README.md) |
| 5 | Redis and Lua Toolkit | [libraries/redis-toolkit](../libraries/redis-toolkit/README.md) |
| 6 | Knowledge Engine | [libraries/knowledge-engine](../libraries/knowledge-engine/README.md) |
| 7 | Enterprise Tool Registry | [libraries/tool-registry](../libraries/tool-registry/README.md) |
| 8 | Agent Runtime | [libraries/agent-runtime](../libraries/agent-runtime/README.md) |
| 9 | Enterprise Document Engine | [libraries/document-engine](../libraries/document-engine/README.md) |
| 10 | API Foundation | [libraries/api-foundation](../libraries/api-foundation/README.md) |
| 11 | PostgreSQL Toolkit | [libraries/postgres-toolkit](../libraries/postgres-toolkit/README.md) |
| 12 | AWS Infrastructure Modules | [infrastructure/terraform](../infrastructure/terraform/README.md) |
| 13 | Data Pipeline Toolkit | [data](../data/README.md) |
| 14 | Cross-industry Reference Applications | [examples](../examples/README.md) |
