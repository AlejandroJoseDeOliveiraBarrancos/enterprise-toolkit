# Quality standards

These criteria apply to every library, in addition to the acceptance criteria in its own README.

| Requirement | Acceptance criterion |
|---|---|
| Independence | Installable without unrelated components |
| Portability | No hardcoded client credentials, URLs or business rules |
| Extensibility | New providers can be added using documented interfaces |
| Compatibility | Versioned public interfaces with compatibility tests |
| Reliability | Unit tests and BDD scenarios, including failure recovery |
| Security | Permission boundaries, secret management and data isolation |
| Documentation | Installation instructions, API reference and working examples |
| Distribution | Automated releases to a package or container registry |
| Observability | Configurable logs, metrics and traces |
| Reproducibility | Automated tests and benchmark execution |
| Adoption | Used successfully by at least two distinct reference applications |

The Adoption criterion can only be met once the reference applications exist, so a package may be released before it is satisfied. See [completion, adoption and impact](../adoption.md#completion-adoption-and-impact).

The techniques used to meet these criteria are described in [Engineering practices](engineering-practices.md).

## What these standards do not claim

Meeting them does not make a package enterprise-ready. That would also require real operational adoption, support and security validation. Do not describe a package as enterprise-ready on the strength of this checklist.
