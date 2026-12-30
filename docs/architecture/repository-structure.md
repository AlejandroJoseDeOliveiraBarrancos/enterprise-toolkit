# Repository structure

```text
enterprise-toolkit/
├── libraries/                  Installable Python packages
│   ├── ai-evals/
│   ├── ai-runtime/
│   ├── agent-runtime/
│   ├── knowledge-engine/
│   ├── tool-registry/
│   ├── api-foundation/
│   ├── telemetry/
│   ├── postgres-toolkit/
│   ├── redis-toolkit/
│   │   ├── scripts/            Lua scripts
│   │   └── adapters/
│   └── document-engine/
│       ├── filters/            Lua filters for Pandoc
│       ├── latex/
│       │   ├── classes/
│       │   └── templates/
│       └── renderers/
│
├── data/                       data-pipelines toolkit
│   ├── connectors/
│   ├── airflow-operators/
│   └── dbt-macros/
│
├── infrastructure/
│   └── terraform/              aws-infrastructure modules
│       ├── networking/
│       ├── containers/
│       ├── postgres/
│       ├── storage/
│       ├── messaging/
│       └── observability/
│
├── templates/                  Starting points for new projects
│   ├── python-api/
│   ├── agent-service/
│   └── data-pipeline/
│
├── examples/                   Reference applications
│   ├── healthcare/
│   ├── factoring/
│   └── financial-intelligence/
│
├── benchmarks/                 Reproducible measurements
├── specifications/             Executable behavior scenarios
│   └── features/
├── agency/                     AI engineering team for this repository
│   ├── skills/
│   ├── guardrails/
│   ├── hooks/
│   ├── profiles/
│   └── evals/
│
├── docs/                       Cross-cutting documentation
└── .github/                    CI and release workflows
```

Two component names differ from their folders: `data-pipelines` lives in `data/`, and `aws-infrastructure` lives in `infrastructure/terraform/`.

## Packaging rules

- Python packages, Terraform modules and container images are versioned independently of one another.
- LangGraph, Bedrock, Redis, Pandoc, LaTeX and other provider-specific or system dependencies are optional for packages that do not require them.
- Nothing under `libraries/`, `data/` or `infrastructure/` may import from `examples/` or `agency/`.

## Where new work goes

| You are adding… | Put it in |
|---|---|
| A capability that several applications need | An existing package, or a new one under `libraries/` |
| A business rule, schema or workflow | The consuming application |
| Support for another provider | An adapter in the relevant library |
| A behavior scenario, within one package or across several | `specifications/features/` |
| A skill, guardrail, hook, profile or eval for AI assistants | `agency/` |
| A performance claim | `benchmarks/`, so that it can be reproduced |
