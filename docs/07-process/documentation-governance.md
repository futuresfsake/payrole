# Documentation governance

Documentation is part of the product: it must be findable, accurate for its stated status, and safe to use. This policy keeps the current prototype and the larger target design distinguishable as the repository grows.

## Choose the right home

Keep documents with the domain they govern. Use the existing numbered areas rather than creating a parallel top-level taxonomy:

| Content | Location |
|---|---|
| Vision, risks, gaps, and open decisions | `00-overview/` |
| Product scope, stories, flows, and wireframes | `01-product/` |
| Requirements, business rules, and access requirements | `02-requirements/` |
| Architecture, APIs, data design, ADRs, and TDDs | `03-design/` |
| Security controls | `04-security/` |
| Test strategy and quality evidence | `05-quality/` |
| Runtime operations and recovery | `06-operations/` |
| Team process and documentation policy | `07-process/` |
| Contributor how-tos | `08-guides/` |
| Compliance references and verification | `09-compliance/` |
| Superseded review records | `10-reviews/` |

Prefer updating the existing canonical document over creating a duplicate. Create a subfolder only when a topic has enough related documents to justify one. Keep machine-readable contracts and executable examples beside the code or data they describe; link them from the relevant design page.

## State what a document means

Every document must make its authority clear in its opening text:

- **Current implementation:** supported by source, tests, or an exercised operational procedure.
- **Target / proposed:** desired behavior or architecture not yet implemented or operationally verified.
- **Decision:** an ADR records the decision and status; accepted means approved intent, not proof of implementation.
- **Historical:** superseded or archived material is retained for context and links to the current replacement when available.

Use the lightest-weight status statement that avoids ambiguity; do not add mandatory front matter to every existing page. For implementation claims, point to the source, contract, test, or operational evidence. When reality and intent diverge, state the gap and update the right source rather than copying the same claim into multiple documents.

## Change and review workflow

1. Make documentation changes with the product or process change they describe, in the same PR.
2. Update the owning page, the [documentation index](../README.md), and affected links when adding, moving, renaming, or superseding a document.
3. Keep stable IDs and update the [traceability matrix](../02-requirements/traceability-matrix.md) when requirements, stories, or their verification evidence change.
4. Record architecture decisions in an ADR. Mark replaced decisions as superseded and link to the replacement; do not silently rewrite decision history.
5. For legal or compliance statements, cite the primary source and mark unverified rates, thresholds, or rules `VERIFY`. A citation does not replace legal review.
6. Review code examples and setup commands against the actual scripts and paths. Do not document planned tools as available commands.
7. Check local links and render Markdown/diagrams in the PR review. Run the relevant tests or validation for executable examples and contracts.

## Safety and maintenance

- Use synthetic data only. Never include real employee, customer, credential, or production information.
- Keep operational instructions scoped to systems that exist. Label unimplemented infrastructure and controls as target state.
- Preserve useful history, but remove superseded pages from the main reading path and make the replacement explicit.
- Prefer short pages with one clear purpose. Split a page when it has distinct audiences, owners, or change lifecycles; preserve a landing page that links the parts.
- Revisit the index and affected docs whenever the repository structure, build commands, API contract, or operational model changes.

The [documentation index](../README.md) defines the current map and source-of-truth hierarchy. The [branching policy](branching.md) and [definition of done](definition-of-done.md) define how documentation changes are delivered with code.
