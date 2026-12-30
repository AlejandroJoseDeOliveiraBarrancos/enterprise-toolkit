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
│   └── postgres-toolkit/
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
├── bdd/                        Executable behavior scenarios
├── docs/                       Cross-cutting documentation
└── .github/                    CI and release workflows
```

Two component names differ from their folders: `data-pipelines` lives in `data/`, and `aws-infrastructure` lives in `infrastructure/terraform/`.

## Packaging rules

- Python packages, Terraform modules and container images are versioned independently of one another.
- LangGraph, Bedrock and other provider-specific dependencies are optional for packages that do not require them.
- Nothing under `libraries/`, `data/` or `infrastructure/` may import from `examples/`.

## Where new work goes

| You are adding… | Put it in |
|---|---|
| A capability that several applications need | An existing package, or a new one under `libraries/` |
| A business rule, schema or workflow | The consuming application |
| Support for another provider | An adapter in the relevant library |
| A behavior scenario, within one package or across several | `bdd/` |
| A performance claim | `benchmarks/`, so that it can be reproduced |
