---
name: document-feature-design
description: Draft or update a source-grounded feature design, RFC, or architecture decision record (ADR), including material architecture gaps in a PR review.
---

# Document a feature design

Explain the decision to a new engineer and make its evidence traceable for maintainers. Default to a local draft in the requested or established location, then `docs/design/`. Without a repository, use the supplied brief and workspace destination.

## Establish the baseline

- **Proposal** — Separate approved requirements from the proposed solution. Cite the brief's version or dated snapshot. Mark planned validation. Attribute ownership or approval only when a source assigns it.
- **Implemented feature** — Pin each revision and trace a representative path and material failures or recovery. Retain a scoped patch or snapshot for uncommitted work. Verify acceptance, implementation and deployment separately.
- **Update or review** — Preserve accepted rationale. Refresh facts and criteria, linking the authoritative decision. Keep a review draft beside the review record unless tracked edits were requested. [Handoff](references/review-handoff.md)

Keep the current lead. For standalone project work, read `.ai-skills.json` once if present. Apply [role preferences and user overrides](references/model-policy.md) when assigning work. Authors return the artifact, sources and checks to the lead.

## Write for the decision

Keep the overview and canonical decision or ADR link in the primary document. Compare credible alternatives on the deciding constraint. Explain consequences and what evidence would change the choice. A [short ADR](examples/concise-adr.md) can do this in paragraphs. For substantial designs, [map entry points, critical invariants and cross-component scenarios](references/authoring-guide.md#support-implementation-review). [Feature template](assets/design-document-template.md)

Follow destination conventions. Keep one source inventory with baselines and verification time. Check claims and links against those sources.

## Verify delivery

For primary Markdown, include the [discovery marker](references/discovery-metadata.md) and run the validator with its [dependencies](scripts/requirements.txt). If frontmatter is prohibited, use a header table or list and omit both the marker and its flag.

```bash
python3 <skill-dir>/scripts/validate_design_document.py <document> --project-root <destination-root> --require-discovery-metadata
```

Use [section aliases or destination-native checks](references/authoring-guide.md#validate-and-deliver) for custom formats. Fix errors, assess warnings and verify the saved artifact. Report its location, sources, checks and remaining gaps.
