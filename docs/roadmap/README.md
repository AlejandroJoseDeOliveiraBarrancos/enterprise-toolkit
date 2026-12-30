# Roadmap

Twelve small projects, delivered in four phases as reusable libraries, infrastructure modules and reference applications. This page covers order, effort, dependencies and status. What each project contains is defined in its [specification](../README.md#project-specifications).

## Phases

| Phase | Weeks | Projects | Outcome |
|---|---|---|---|
| **I. Applied AI foundations** | 1–4 | 1–4 | Model access, evaluation and monitoring that existing AI integrations and document extraction workflows can use immediately |
| **II. Agentic systems** | 5–8 | 5–7 | Retrieval, governed tools and persistent agent workflows |
| **III. Enterprise infrastructure** | 9–12 | 8–10 | Service conventions, reliable data access and cloud deployment |
| **IV. Data engineering and adoption** | 13–16 | 11–12 | Large-scale ingestion, and proof of reuse across industries |

## Progress tracker

**0 of 12 completed.** A project is complete when its acceptance criteria pass and it has a usable release.

| Done | # | Project | Phase | Effort |
|:---:|---:|---|:---:|---:|
| ☐ | 1 | [Repository and release foundation](../engineering/repository-foundation.md) | I | 3–5 h |
| ☐ | 2 | [AI Runtime](../../libraries/ai-runtime/README.md) | I | 7–10 h |
| ☐ | 3 | [AI Evaluations](../../libraries/ai-evals/README.md) | I | 8–12 h |
| ☐ | 4 | [Telemetry](../../libraries/telemetry/README.md) | I | 5–8 h |
| ☐ | 5 | [Knowledge Engine](../../libraries/knowledge-engine/README.md) | II | 10–14 h |
| ☐ | 6 | [Enterprise Tool Registry](../../libraries/tool-registry/README.md) | II | 6–9 h |
| ☐ | 7 | [Agent Runtime](../../libraries/agent-runtime/README.md) | II | 9–13 h |
| ☐ | 8 | [API Foundation](../../libraries/api-foundation/README.md) | III | 4–6 h |
| ☐ | 9 | [PostgreSQL Toolkit](../../libraries/postgres-toolkit/README.md) | III | 6–9 h |
| ☐ | 10 | [AWS Infrastructure](../../infrastructure/terraform/README.md) | III | 10–14 h |
| ☐ | 11 | [Data Pipeline Toolkit](../../data/README.md) | IV | 10–14 h |
| ☐ | 12 | [Cross-industry Reference Applications](../../examples/README.md) | IV | 8–12 h |
| | | **Total** | | **86–126 h** |

The estimates cover narrowly scoped MVPs. Production hardening and real organizational adoption need additional time.

### Duration by weekly pace

Based on the 106-hour midpoint, rounded up:

| Hours per week | Weeks for all 12 projects |
|---:|---:|
| 4 | 27 |
| 8 | 14 |
| 12 | 9 |
| 20 | 6 |

The phase calendar uses 16 weeks at 6–8 hours per week.

## Parallel track: Agency

[Agency](../../agency/README.md#build-order), the AI engineering team that helps build the toolkit, develops alongside these projects. It has its own stages and is not included in the 12 projects or the hour estimates.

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
    subgraph p2["Phase II: Agentic systems"]
        knowledge["5. Knowledge Engine"]
        tools["6. Tool Registry"]
        agent["7. Agent Runtime"]
    end
    subgraph p3["Phase III: Enterprise infrastructure"]
        api["8. API Foundation"]
        postgres["9. PostgreSQL Toolkit"]
        aws["10. AWS Infrastructure"]
    end
    subgraph p4["Phase IV: Data engineering and adoption"]
        data["11. Data Pipelines"]
        apps["12. Reference Applications"]
    end

    foundation --> runtime
    foundation --> tools
    foundation --> api
    foundation --> postgres
    runtime --> evals
    runtime --> telemetry
    runtime --> knowledge
    runtime --> agent
    tools --> agent
    telemetry --> agent
    api --> aws
    postgres --> aws
    postgres --> data
    evals --> apps
    knowledge --> apps
    agent --> apps
    aws --> apps
    data --> apps
```

The source plan listed these nodes but its arrows were not preserved. The arrows above were derived from the project specifications and should be reviewed.

## Sequencing constraints

Some acceptance criteria need something that is scheduled later. Plan a small stand-in for each:

| Project | Criterion | Needs | Suggested stand-in |
|---|---|---|---|
| 4. Telemetry | Trace an API request through model execution and database operations | API and database work (8, 9) | A minimal FastAPI app with one query |
| 7. Agent Runtime | Run two unrelated business workflows | Reference applications (12) | Two small sample workflows |
| 8. API Foundation | Two example APIs share conventions | Reference applications (12) | Two minimal services |
| 10. AWS Infrastructure | Deploy one functional reference application | Reference applications (12) | Bring forward a thin slice of one application |

## First milestone

Bring the first four projects to usable condition and demonstrate them against one existing business workflow, where authorized, before expanding the toolkit. This produces evidence within weeks rather than after several months.
