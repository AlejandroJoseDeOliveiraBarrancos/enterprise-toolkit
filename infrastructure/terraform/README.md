# aws-infrastructure

Standardized, configurable Terraform modules for deploying the toolkit and the services that consume it to AWS.

**Project 10** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it to deploy a containerized service with a database, storage and messaging, without designing the cloud setup from the beginning. Each deployment supplies its own configuration.

**Technologies:** AWS, Terraform, GitHub Actions, Docker, IAM.

## Modules

| Module | Provides |
|---|---|
| [networking](networking/README.md) | VPC and IAM |
| [containers](containers/README.md) | Container services on ECS with Fargate |
| [postgres](postgres/README.md) | RDS PostgreSQL |
| [storage](storage/README.md) | S3 |
| [messaging](messaging/README.md) | SQS |
| [observability](observability/README.md) | Monitoring configuration |

Automated CI/CD deployment through GitHub Actions is also part of this project. Its workflows live in `.github/workflows/`.

## Topology

```mermaid
flowchart TB
    github["GitHub Actions"] -->|"short-lived credentials through OIDC"| iam

    subgraph aws["AWS account"]
        iam["IAM roles"]
        subgraph vpc["VPC"]
            ecs["ECS / Fargate<br/>container services"]
            rds[("RDS PostgreSQL")]
        end
        s3[("S3")]
        sqs["SQS"]
        bedrock["Bedrock"]
        monitoring["Monitoring"]
    end

    iam -->|"permits deployment"| ecs
    ecs --> rds
    ecs --> s3
    ecs <--> sqs
    ecs --> bedrock
    ecs -.->|"logs and metrics"| monitoring
```

## Acceptance criteria

- [ ] One functional reference application is deployed to AWS.
- [ ] Infrastructure is provisioned through Terraform.
- [ ] GitHub Actions authenticates using OIDC rather than permanent AWS access keys.
- [ ] Deployment configuration contains no hardcoded secrets.
- [ ] Modules support separate development and production configurations.
- [ ] A teardown procedure successfully removes the demonstration infrastructure.
- [ ] Costs and resource configurations are documented.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
