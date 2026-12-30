# knowledge-engine

A reusable, domain-independent document ingestion and retrieval system for connecting LLMs to enterprise knowledge.

**Project 6** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when answers must come from an organization's own documents, cite their evidence, and respect who is allowed to read what.

**Technologies:** PostgreSQL, pgvector, PostgreSQL full-text search, Python, Pydantic, Bedrock embeddings.

## How it works

```mermaid
flowchart TB
    subgraph indexing["Indexing"]
        direction LR
        docs["Documents"] --> ingest["Ingestion"] --> chunk["Chunking"] --> embed["Embeddings"]
    end
    subgraph store["PostgreSQL"]
        direction LR
        vector[("Vector index")]
        text[("Full-text index")]
    end
    subgraph retrieval["Retrieval"]
        direction LR
        query["Query"] --> filter["Metadata and<br/>access filters"] --> search["Hybrid search"] --> evidence["Ranked evidence"]
    end
    embed --> vector
    chunk --> text
    vector --> search
    text --> search
```

Access filters are part of the search itself, so a document that the caller may not read never becomes a candidate result.

## Capabilities

- PDF and text ingestion
- Configurable chunking strategies
- Embedding provider adapters
- Hybrid search, combining vector and keyword search
- Document versioning
- Metadata and authorization filters
- Evidence references that attribute each result to its source

**After the MVP:** HTML and JSON ingestion, and reranking. Also programmable document transformations with Pandoc and Lua, and trusted Lua scripts that let an application configure behavior. These belong to the component's overall scope but not to the project's MVP feature list.

## Acceptance criteria

- [ ] At least 50 real public documents are indexed.
- [ ] Incremental reindexing is supported.
- [ ] Reingestion does not create duplicate chunks.
- [ ] Both vector and full-text retrieval are supported.
- [ ] Recall@5 is at least 85% on a curated test set of 30 queries.
- [ ] Tenant or document access filters pass isolation tests.
- [ ] It works with two unrelated document collections.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.

## Reference datasets

Healthcare documentation and public procurement contracts. See [References](../../docs/references.md#datasets).
