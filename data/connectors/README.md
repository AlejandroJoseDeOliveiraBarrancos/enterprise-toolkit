# connectors

Read external data and land it in the bronze layer. Part of [data-pipelines](../README.md).

- REST API ingestion connector
- File ingestion connector for CSV and JSON
- Incremental synchronization
- Checkpoint management
- Deduplication
- Metadata and schema validation

A connector knows how to read a type of source. It does not know what the fields mean; the application supplies the mapping.
