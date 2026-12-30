# Guardrails

Rules for AI assistants working in this repository. They are instructions, not technical enforcement. A rule that must never be broken also needs a [hook](../hooks/README.md), a permission setting or a CI check.

## Never

- Add employer or client code, data or business rules. See [ownership boundaries](../../docs/vision.md#ownership-boundaries).
- Put industry-specific concepts in a library. Apply the [review test](../../docs/architecture/domain-independence.md#review-test).
- Write secrets, tokens or personal data to any file.
- Mark an acceptance criterion or project as done without evidence that it passes.
- Weaken, skip or delete a test to make a build pass.
- Add AI attribution to commits or pull requests.

## Ask first

- Before committing, pushing, publishing a release or changing cloud resources.
- Before adding a runtime dependency to a library.
- Before changing a public interface.

## Always

- Follow the [quality standards](../../docs/engineering/quality-standards.md) and the component's README.
- Describe behavior with [BDD scenarios](../../specifications/README.md), not integration tests.
- Keep each fact in [one home](../../docs/README.md#where-each-kind-of-information-lives) and link to it.
- Report what was not tested.
