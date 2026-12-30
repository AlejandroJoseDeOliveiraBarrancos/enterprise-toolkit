# Domain independence

**Business rules belong to the consuming application, not to the reusable library.** This is the most important architectural principle in the repository.

## Who owns what

| The reusable library provides | The client application provides |
|---|---|
| Document extraction framework | Insurance document schemas |
| Workflow execution engine | Factoring approval workflow |
| Evaluation framework | What constitutes an accurate medical extraction |
| Financial tool registration | Client-specific financing calculations |
| Data ingestion | Source-specific field mappings |
| RAG engine | Healthcare policies and contracts |
| Document generation engine | Report content and company branding |
| Audit logging | Client-specific retention requirements |
| Authentication interfaces | Identity provider configuration |
| Cloud infrastructure modules | Individual deployment configuration |

## Example

`agent-runtime` must not contain a concept called `InsuranceClaimAgent`. It provides the execution capabilities that any client needs to implement that agent; the agent itself lives in the client's application.

## Review test

Ask these questions about any change to a library:

1. Does a name, field or constant refer to a particular industry or client?
2. Would an application in a different industry have to change or ignore this code?
3. Is a client's credential, URL or policy embedded in it?

If any answer is yes, the code belongs in the application, or behind an interface that the application implements.
