# Architecture overview

## System map

Applications depend on the toolkit. The toolkit never depends on an application: the reference applications demonstrate that it works, and must not become dependencies of it.

```mermaid
flowchart TB
    subgraph apps["Consuming applications"]
        direction LR
        health["Healthcare"]
        factoring["Factoring"]
        finance["Finance"]
        future["Future clients"]
    end

    subgraph toolkit["Reusable engineering toolkit"]
        direction TB
        subgraph ai["AI and agents"]
            direction LR
            runtime["AI model access<br/>ai-runtime"]
            evals["AI evaluation<br/>ai-evals"]
            agent["Agent orchestration<br/>agent-runtime"]
            knowledge["Knowledge retrieval<br/>knowledge-engine"]
            tools["Enterprise integrations<br/>tool-registry"]
        end
        subgraph backend["Backend and data"]
            direction LR
            api["API conventions<br/>api-foundation"]
            pg["Database utilities<br/>postgres-toolkit"]
            data["Data pipelines<br/>data-pipelines"]
            redis["Distributed coordination<br/>redis-toolkit"]
            document["Document generation<br/>document-engine"]
        end
        subgraph platform["Platform"]
            direction LR
            tel["Observability<br/>telemetry"]
            aws["Cloud infrastructure<br/>aws-infrastructure"]
        end
    end

    apps -->|"depend on"| toolkit
```

The [component table](../../README.md#components) describes each responsibility. The order in which components are built is a separate concern, covered by the [dependency graph](../roadmap/README.md#dependency-graph) in the roadmap.

## Dependency separation

The toolkit follows Clean Architecture and Hexagonal Architecture. Application code talks to library interfaces (ports). Provider-specific code sits behind those interfaces in adapters, so changing a provider does not change the workflow.

```mermaid
flowchart TB
    subgraph client["Client application"]
        workflows["Domain workflows"]
        custom["Client-specific adapter"]
    end

    subgraph library["Reusable library"]
        ports["Library interfaces"]
        subgraph adapters["Optional adapters"]
            direction LR
            bedrock["Bedrock adapter"]
            openai["OpenAI adapter"]
            postgres["PostgreSQL adapter"]
        end
    end

    workflows -->|"calls"| ports
    bedrock -.->|"implements"| ports
    openai -.->|"implements"| ports
    postgres -.->|"implements"| ports
    custom -.->|"implements"| ports
```

Two consequences:

- A client can write its own adapter without changing the library.
- An adapter's dependencies are installed only by those who use that adapter. See [packaging rules](repository-structure.md#packaging-rules).

## Component diagrams

Internal flows are documented with the component they describe:

- [Document indexing and retrieval](../../libraries/knowledge-engine/README.md#how-it-works)
- [Agent execution loop](../../libraries/agent-runtime/README.md#how-it-works)
- [Distributed coordination](../../libraries/redis-toolkit/README.md#how-it-works)
- [Document generation](../../libraries/document-engine/README.md#how-it-works)
- [AWS deployment topology](../../infrastructure/terraform/README.md#topology)
- [Bronze, silver and gold data flow](../../data/README.md#how-it-works)
