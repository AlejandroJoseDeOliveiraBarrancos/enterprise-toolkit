# Vision

## Purpose

Companies that adopt AI keep rebuilding the same foundations: model access, evaluation, retrieval, agent execution, observability, data ingestion and cloud deployment. This toolkit packages those foundations once, so that each new project or client engagement starts from a mature set of capabilities instead of from zero.

The long-term intent is a collection of reusable intellectual assets that forms the base of an engineering practice and grows with every project.

## Objectives

- **Reusability:** reduce development effort across future projects and clients.
- **Technical leadership:** show the ability to design, standardize and distribute engineering capabilities across teams.
- **Employability:** demonstrate the capabilities that AI, backend and cloud engineering roles ask for. See [Career strategy](strategy/career-strategy.md).

## Why a toolkit rather than another portfolio project

| Traditional portfolio project | Reusable engineering ecosystem |
|---|---|
| Solves one business problem | Solves recurring organizational problems |
| Demonstrates implementation | Demonstrates architecture and engineering strategy |
| Used by one application | Adoptable across multiple applications |
| Usually has one deployment | Provides repeatable deployment patterns |
| Limited long-term utility | Can accumulate value across future clients |
| Demonstrates personal productivity | Can demonstrate improvements to team productivity |

## What makes it distinctive

The combination matters more than any single technology: AI evaluations, BDD, distributed coordination with Lua, and automated LaTeX reports. Together they support systems that run intelligent workflows, check that the results are correct, and automatically produce professional, auditable evidence of those results.

## Principles

1. **Integrate, don't recreate.** LangGraph, OpenTelemetry and similar frameworks already exist. The toolkit adds narrowly scoped integrations and abstractions around capabilities that are needed repeatedly.
2. **Keep business rules out.** They belong to the consuming application. See [Domain independence](architecture/domain-independence.md).
3. **Make each component stand alone.** Adopting one must never require adopting the others.
4. **Prove reuse with evidence.** A component counts as reusable once separate applications use it unchanged. See [Reuse and adoption](adoption.md).
5. **Add technology only for a problem.** Each one must solve something the toolkit needs. See [decision 0002](decisions/0002-coordination-documents-and-bdd.md).

## Ownership boundaries

- The reusable core is developed independently of any employer.
- Dependencies must be appropriately licensed.
- Each employer's proprietary code, data and business rules stay outside this repository.
