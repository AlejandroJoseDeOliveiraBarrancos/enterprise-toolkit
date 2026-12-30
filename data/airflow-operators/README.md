# airflow-operators

Reusable Airflow operators that run the [connectors](../connectors/README.md) and dbt on a schedule. Part of [data-pipelines](../README.md).

Operators contain orchestration only. Ingestion logic stays in the connectors, so it can also run and be tested without Airflow.
