# PayRole documentation

This index is the entry point for product, engineering, security, and operations documentation. The repository is an active prototype, so the docs intentionally include both current implementation guidance and a broader target design. Use the status guidance below before relying on a document as a description of deployed behavior.

## Start by role

| Reader | Suggested path |
|---|---|
| Contributor | [Local development](08-guides/local-development.md) → [workflows](07-process/workflows.md) → [definition of done](07-process/definition-of-done.md) |
| Product / business analyst | [Vision](00-overview/vision.md) → [milestones](01-product/milestones.md) → [specs](02-requirements/specs.md) → [traceability](02-requirements/traceability-matrix.md) |
| Engineer | [Repository HLD](03-design/hld/high-level-design.md) → [design architecture](03-design/design-architecture.md) → [ADRs](03-design/adr/README.md) → [TDDs](03-design/tdd/README.md) |
| Security / privacy | [Security index](04-security/README.md) → [compliance index](09-compliance/README.md) → [threat model](04-security/threat-model.md) |
| Operations | [Deployment](06-operations/deployment.md) → [monitoring](06-operations/monitoring.md) → [incident response](06-operations/incident-response.md) → [backup and DR](06-operations/backup-dr.md) |
| Reviewer | [Review archive](10-reviews/README.md); current decisions remain in their owning documents and ADRs |

## Documentation map

| Area | Owns | Start here |
|---|---|---|
| [00-overview](00-overview/) | Vision, risks, gaps, open decisions, and change records | [Vision](00-overview/vision.md) |
| [01-product](01-product/) | Product scope, stories, milestones, flows, and wireframes | [Milestones](01-product/milestones.md) |
| [02-requirements](02-requirements/) | Functional, business, quality, integration, and access requirements | [Specs](02-requirements/specs.md) |
| [03-design](03-design/) | Architecture, API and data design, ADRs, and technical designs | [High-level design](03-design/hld/high-level-design.md) |
| [04-security](04-security/) | Security controls and security operations | [Security index](04-security/README.md) |
| [05-quality](05-quality/) | Test strategy, quality gates, and payroll cases | [Testing strategy](05-quality/testing-strategy.md) |
| [06-operations](06-operations/) | Deployment, monitoring, incident response, and recovery | [Deployment](06-operations/deployment.md) |
| [07-process](07-process/) | Engineering workflows and contribution policies | [Workflows](07-process/workflows.md) |
| [08-guides](08-guides/) | Practical contributor instructions | [Local development](08-guides/local-development.md) |
| [09-compliance](09-compliance/) | Philippine compliance references and verification status | [Compliance index](09-compliance/README.md) |
| [10-reviews](10-reviews/) | Historical review records; not current policy | [Review archive](10-reviews/README.md) |
| [Database seed](../db/seed/README.md) | Synthetic seed generation, use, and safety checks | [Seed data guide](../db/seed/README.md) |
| [Glossary](GLOSSARY.md) | Shared terminology and acronyms | [Glossary](GLOSSARY.md) |

## Which source is authoritative?

Use the source closest to the behavior being changed:

1. **Implemented behavior:** application source, API route handlers, SQL, and automated tests are authoritative. See [apps/web](../apps/web/) and [db](../db/).
2. **API contract:** [the checked-in OpenAPI document](../apps/web/openapi/payrole.yaml) is the contract for the current prototype. The broader API design is a target specification.
3. **Product and business intent:** requirements, business rules, and accepted ADRs capture intended behavior. When they conflict with the implementation, record and resolve the discrepancy rather than silently treating either as current.
4. **Operations and compliance:** procedures are proposed until exercised or confirmed against the cited primary source. Any `VERIFY` legal value must be rechecked before it is implemented or released.
5. **Historical material:** documents in [10-reviews](10-reviews/) and explicitly superseded ADRs provide context only; they do not override current guidance.

## Status and lifecycle

- **Implemented:** verified in source and tests. The code—not a design sketch—is the final reference.
- **Target / proposed:** intended direction, not evidence that the capability exists or has been deployed.
- **Accepted ADR:** a recorded decision for future implementation; it does not by itself prove the decision is implemented.
- **Superseded / archived:** retained for history and linked to its replacement where one exists.
- **VERIFY:** primary-source confirmation is required for changing legal rates, thresholds, or rules.

The HLD, low-level design, requirements, and many operations documents describe a target system broader than this prototype. Treat them as target / proposed unless a document explicitly identifies implementation evidence. Update their status as work makes them real; do not make a blanket “implemented” claim based on the existence of a document.

## IDs and traceability

- IDs: `FR-` functional requirement, `NFR-` non-functional requirement, `BR-` business rule, `US-` story, `EP-` epic, `ADR-` decision, `TDD-` technical design, `GAP-` gap, `RISK-` risk, `OD-` open decision, and `T-` threat.
- Requirements should link to the story, design decision, and verification evidence that implement them. See the [traceability matrix](02-requirements/traceability-matrix.md).
- Currency is PHP; business dates use `Asia/Manila` unless a document says otherwise. Use ISO 8601 for machine-readable dates.
- Never include customer or production personal data in examples, screenshots, fixtures, or seed data.

## Maintaining these docs

Follow [documentation governance](07-process/documentation-governance.md) when adding, changing, superseding, or archiving a document. Update the index and cross-links with structural changes, and keep implementation instructions executable against the repository as it exists.
