# ai-runtime

A provider-independent interface for integrating generative AI into enterprise applications.

**Project 2** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when an application calls language models and should not be tied to one provider. Typical uses are document extraction, AI chatbots, code review, financial intelligence and agentic workflows.

**Technologies:** Python, Pydantic, Amazon Bedrock, Anthropic and OpenAI adapters, pytest.

## How it works

```mermaid
flowchart LR
    app["Application"] --> invoke["Standard invocation<br/>with prompt version"]
    invoke --> policy["Provider selection,<br/>timeout and retry"]
    policy --> primary["Primary provider"]
    policy -.->|"on failure"| fallback["Fallback provider"]
    primary --> validate{"Output matches<br/>schema?"}
    fallback --> validate
    validate -->|"yes"| result["Typed result with model,<br/>latency, tokens and cost"]
    validate -->|"no"| error["Predictable error"]
```

## Capabilities

- Standardized model invocation
- Structured output validation
- Provider selection and fallback
- Configurable retries and timeouts
- Token usage and cost tracking
- Prompt version metadata

**Optional:** concurrent resource quotas shared between processes, through [`redis-toolkit`](../redis-toolkit/README.md).

## Acceptance criteria

- [ ] One application can switch between two model providers through configuration.
- [ ] Invalid structured responses produce predictable errors.
- [ ] Provider failures and timeouts are covered by automated tests.
- [ ] Each invocation records model, latency and token usage when available.
- [ ] A test adapter is included that requires no live LLM credentials.
- [ ] At least one live Amazon Bedrock BDD scenario passes.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
