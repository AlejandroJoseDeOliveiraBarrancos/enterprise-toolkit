# Roadmap

Fourteen small projects, delivered in four phases as reusable libraries, infrastructure modules and reference applications. This page covers order, effort, dependencies and status. What each project contains is defined in its [specification](../README.md#project-specifications).

## Phases

| Phase | Weeks | Projects | Outcome |
|---|---|---|---|
| **I. Applied AI foundations** | 1–4 | 1–4 | Model access, evaluation and monitoring that existing AI integrations and document extraction workflows can use immediately |
| **II. Agentic systems and documents** | 5–11 | 5–9 | Distributed coordination, retrieval, governed tools, persistent agent workflows and professional reports |
| **III. Enterprise infrastructure** | 12–15 | 10–12 | Service conventions, reliable data access and cloud deployment |
| **IV. Data engineering and adoption** | 16–19 | 13–14 | Large-scale ingestion, and proof of reuse across industries |

## Progress tracker

**0 of 14 completed.** A project is complete when its acceptance criteria pass and it has a usable release.

| Done | # | Project | Distinctive capability | Phase | Effort |
|:---:|---:|---|---|:---:|---:|
| ☐ | 1 | [Repository and release foundation](../engineering/repository-foundation.md) | BDD and automated quality gates | I | 3–5 h |
| ☐ | 2 | [AI Runtime](../../libraries/ai-runtime/README.md) | Provider-independent model execution | I | 7–10 h |
| ☐ | 3 | [AI Evaluations](../../libraries/ai-evals/README.md) | AI regression and quality testing | I | 8–12 h |
| ☐ | 4 | [Telemetry](../../libraries/telemetry/README.md) | End-to-end observability | I | 5–8 h |
| ☐ | 5 | [Redis Toolkit](../../libraries/redis-toolkit/README.md) | Lua and distributed coordination | II | 6–10 h |
| ☐ | 6 | [Knowledge Engine](../../libraries/knowledge-engine/README.md) | RAG and hybrid retrieval | II | 10–14 h |
| ☐ | 7 | [Enterprise Tool Registry](../../libraries/tool-registry/README.md) | MCP and controlled execution | II | 6–9 h |
| ☐ | 8 | [Agent Runtime](../../libraries/agent-runtime/README.md) | LangGraph and distributed execution budgets | II | 9–13 h |
| ☐ | 9 | [Document Engine](../../libraries/document-engine/README.md) | Lua, Pandoc and LaTeX | II | 8–12 h |
| ☐ | 10 | [API Foundation](../../libraries/api-foundation/README.md) | Reusable service conventions | III | 4–6 h |
| ☐ | 11 | [PostgreSQL Toolkit](../../libraries/postgres-toolkit/README.md) | Concurrency and performance optimization | III | 6–9 h |
| ☐ | 12 | [AWS Infrastructure](../../infrastructure/terraform/README.md) | Terraform and automated deployment | III | 10–14 h |
| ☐ | 13 | [Data Pipeline Toolkit](../../data/README.md) | Large-scale data engineering | IV | 10–14 h |
| ☐ | 14 | [Cross-industry Reference Applications](../../examples/README.md) | Cross-industry adoption | IV | 8–12 h |
| | | **Total** | | | **100–148 h** |

The estimates cover narrowly scoped MVPs. Production hardening and real organizational adoption need additional time. So do the [engineering practices](../engineering/engineering-practices.md) that go beyond a project's acceptance criteria.

### Duration by weekly pace

Based on the 124-hour midpoint, rounded up:

| Hours per week | Weeks for all 14 projects |
|---:|---:|
| 4 | 31 |
| 8 | 16 |
| 12 | 11 |
| 20 | 7 |

The phase calendar uses 19 weeks at 6–8 hours per week.

## Parallel track: Agency

[Agency](../../agency/README.md#build-order), the AI engineering team that helps build the toolkit, develops alongside these projects. It has its own stages and is not included in the 14 projects or the hour estimates.

## Dependency graph

The order avoids unnecessary foundational work before capabilities with high professional value are delivered. Arrows are **recommended development dependencies**, not mandatory package dependencies. Runtime coupling should stay as low as possible.

```mermaid
flowchart TB
    subgraph p1["Phase I: Applied AI foundations"]
        foundation["1. Release foundation"]
        runtime["2. AI Runtime"]
        evals["3. AI Evaluations"]
        telemetry["4. Telemetry"]
    end
    subgraph p2["Phase II: Agentic systems and documents"]
        redis["5. Redis Toolkit"]
        knowledge["6. Knowledge Engine"]
        tools["7. Tool Registry"]
        agent["8. Agent Runtime"]
        document["9. Document Engine"]
    end
    subgraph p3["Phase III: Enterprise infrastructure"]
        api["10. API Foundation"]
        postgres["11. PostgreSQL Toolkit"]
        aws["12. AWS Infrastructure"]
    end
    subgraph p4["Phase IV: Data engineering and adoption"]
        data["13. Data Pipelines"]
        apps["14. Reference Applications"]
    end

    foundation --> runtime
    foundation --> redis
    foundation --> tools
    foundation --> document
    foundation --> postgres
    runtime --> evals
    runtime --> telemetry
    runtime --> knowledge
    runtime --> agent
    tools --> agent
    telemetry --> agent
    redis --> agent
    redis --> api
    api --> aws
    postgres --> aws
    postgres --> data
    evals --> apps
    knowledge --> apps
    agent --> apps
    document --> apps
    aws --> apps
    data --> apps
```

The source plan listed these nodes but its arrows were not preserved. The arrows above were derived from the project specifications and should be reviewed.

## Sequencing constraints

Some acceptance criteria need something that is scheduled later. Plan a small stand-in for each:

| Project | Criterion | Needs | Suggested stand-in |
|---|---|---|---|
| 4. Telemetry | Trace an API request through model execution and database operations | API and database work (10, 11) | A minimal FastAPI app with one query |
| 8. Agent Runtime | Run two unrelated business workflows | Reference applications (14) | Two small sample workflows |
| 9. Document Engine | Generate three domain reports, and generate reports through an API | API work and reference applications (10, 14) | Three small sample datasets and a minimal FastAPI app |
| 10. API Foundation | Two example APIs share conventions | Reference applications (14) | Two minimal services |
| 12. AWS Infrastructure | Deploy one functional reference application | Reference applications (14) | Bring forward a thin slice of one application |

## First milestone

Bring the first four projects to usable condition and demonstrate them against one existing business workflow, where authorized, before expanding the toolkit. This produces evidence within weeks rather than after several months.
