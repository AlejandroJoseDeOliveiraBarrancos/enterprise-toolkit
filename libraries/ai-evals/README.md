# ai-evals

Reusable evaluation and regression testing for AI-powered applications, regardless of business domain or model provider.

**Project 3** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it to find out whether a change of model, prompt or code made an AI feature better or worse, and to stop a release when quality drops. The application defines what a correct answer is; this library measures against that definition.

**Technologies:** Python, Pydantic, pytest, Pandas, optional LLM-based evaluators.

## How it works

```mermaid
flowchart LR
    dataset["Versioned dataset"] --> run["Evaluation run"]
    a["Model or prompt A"] --> run
    b["Model or prompt B"] --> run
    run --> evaluators["Evaluators"]
    evaluators --> report["HTML or JSON report:<br/>accuracy, latency, cost"]
    report --> gate{"Threshold met?"}
    gate -->|"yes"| pass["CI passes"]
    gate -->|"no"| fail["CI fails"]
```

## Capabilities

- Dataset management and versioning
- Configurable evaluators:
  - exact match
  - field level
  - structured output
  - semantic
- Regression testing
- Cost and latency benchmarking
- Model and prompt comparisons
- HTML or JSON evaluation reports
- CI/CD quality gates

**Optional:** PDF evaluation reports, through [`document-engine`](../document-engine/README.md).

## Acceptance criteria

- [ ] At least four evaluator types are supported.
- [ ] A benchmark containing at least 50 representative test cases runs.
- [ ] Intentionally introduced quality regressions are detected.
- [ ] Accuracy, latency and cost are reported per evaluation run.
- [ ] Two models or prompt versions can be compared.
- [ ] A CI pipeline fails when a configured quality threshold is not met.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.

## First reference implementation

Insurance document extraction, using public or synthetic documents.
