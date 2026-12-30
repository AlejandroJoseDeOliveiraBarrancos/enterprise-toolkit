# data-pipelines

General-purpose components for ingesting, processing and validating large external enterprise datasets.

**Project 13** · Status: planned, not implemented · [Schedule](../docs/roadmap/README.md)

## When to use it

Use it to bring data from APIs or files into PostgreSQL repeatedly and safely: restarting where it stopped, without duplicates, and with bad records set aside.

Business-specific transformations and field mappings stay in the consuming application.

**Technologies:** Airflow, dbt, PostgreSQL, S3, Parquet, Python.

## Parts

| Folder | Responsibility |
|---|---|
| [connectors](connectors/README.md) | Read from sources, incrementally and restartably |
| [airflow-operators](airflow-operators/README.md) | Schedule and run ingestion |
| [dbt-macros](dbt-macros/README.md) | Transform data and check its quality |

## How it works

```mermaid
flowchart TB
    sources["APIs, CSV, JSON"] --> connector["Ingestion connector"]
    connector --> check{"Schema valid?"}
    check -->|"no"| quarantine[("Quarantine")]
    check -->|"yes"| bronze[("Bronze<br/>raw records")]
    bronze --> dbt["dbt transformations"]
    dbt --> silver[("Silver<br/>clean records")]
    silver --> models["Business models<br/>owned by the application"]
    models --> gold[("Gold<br/>ready for use")]
    checkpoint[("Checkpoint")] <-.->|"resume position"| connector
    airflow["Airflow schedule"] -.-> connector
    airflow -.-> dbt
```

**Optional:** temporary job claims shared between workers, through [`redis-toolkit`](../libraries/redis-toolkit/README.md).

**After the MVP:** trusted Lua scripts that let an application configure behavior.

## Acceptance criteria

- [ ] Data is ingested from at least two distinct real public sources.
- [ ] At least one million records are processed.
- [ ] Interrupted ingestion jobs can be restarted.
- [ ] Reprocessing does not duplicate records.
- [ ] Malformed records are quarantined.
- [ ] Airflow executes scheduled workflows.
- [ ] dbt performs transformations and automated data-quality checks.
- [ ] Every ingested batch maintains source and ingestion metadata.

The [shared quality standards](../docs/engineering/quality-standards.md) also apply. The planned sources, including SECOP II and ADRES, are listed in [References](../docs/references.md#datasets).
