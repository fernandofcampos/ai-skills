# Authoring and validation guide

## Resolve scope and destination

Infer the feature, sources, source roots, destination, and delivery endpoint from the request and context. Ask only when a missing choice materially changes scope, accuracy, or destination; otherwise state the assumption. Inspect applicable guidance and existing documents for naming, metadata, links, diagrams, and ADR mutation conventions.

Resolve a relative destination against the documented project root: prefer the user's explicit root, then the repository containing the supplied sources. With multiple repositories, identify each source root and choose one destination root; ask if the destination remains ambiguous. Prefer the established documentation location, otherwise `<project-root>/docs/design/<feature-slug>.md`.

For a proposal without a repository, use the supplied specification or conversation as the source. Record its identifier, version or dated snapshot and verification time. Use an explicit destination, otherwise the workspace's deliverable location; do not invent a repository or require code discovery. The destination root for validation is the folder containing the deliverable, not an implied source repository.

Inspect the destination before writing. Update an existing document only when the request or project context identifies it as the target; preserve unrelated changes. Default to a local draft. A requested commit, push, or PR authorizes its necessary Git prerequisites only for the intended documentation changes; a lower endpoint does not authorize a later one. Stop if a prerequisite conflicts with explicit instructions or cannot be isolated. External publication does not authorize Git history.

## Establish evidence and its limits

- Separate decision, implementation, and deployment status. Branch code establishes behavior at that snapshot; it does not establish acceptance or deployment.
- Refresh mutable sources when current state matters. For **each repository**, record its identity, exact revision, snapshot kind, relevant source paths, and verification time. Read the recorded revision, checking that the inspected files match it. When intentionally including uncommitted changes, identify the base revision and retain a scoped patch or source snapshot with a content digest and affected paths, including relevant untracked files. Never attribute dirty working-tree content solely to `HEAD` or silently clean the user's checkout. Preserve sensitive evidence in an appropriately restricted location.
- For material accepted requirements and decisions, preserve an identifiable criteria version or retained content snapshot, authority/status and verification time. On resumption, reassess these and relevant architectural context even if code revisions are unchanged; distinguish accepted changes from proposals and preserve historical decisions. Follow the shared [handoff and freshness contract](review-handoff.md).
- For non-repository sources, record a version or identifiable dated/content snapshot. Label inaccessible or stale evidence as unverified. A PR number, branch name, or mutable URL alone is not a reproducible baseline.
- Classify material claims as confirmed behavior at the baseline, approved decision, proposal, inference, or unresolved. Cite authoritative sources beside current-behavior and approved-decision claims. Use code, tests, configuration, schemas, and runtime evidence for behavior; specifications and recorded decisions for intent and rationale. Do not invent approval, owners, or historical rationale.
- Keep one source inventory. Use a separate evidence-status section for material assumptions, inferences, conflicts, and gaps, with resolution or owner when known; state explicitly if none were identified. Do not repeat every supported claim in that section.

For a code-backed feature, trace a primary path and material failure or recovery paths end to end. Investigate boundaries, state ownership, contracts, invariants, concurrency, and operational consequences only as they affect the design. Stop when the relevant paths, status claims, and decisions have evidence or a clearly bounded gap. Inspect adjacent systems only if their behavior could change a decision or material consequence.

For a proposal, search supplied code roots only when available and relevant. Report “not found in the inspected sources,” “sources unavailable,” or “not investigated” as appropriate; a bounded search cannot prove that implementation does not exist elsewhere. Continue from sufficient proposal evidence.

After this bounded context assessment, the lead selects the authoring path using the shared policy. Pass exact sources, decisions, gaps, destination and validation expectations to an assigned author. The author returns the artifact and evidence; the lead verifies the material claims and requested delivery. Do not repeat the full investigation merely to use a second model.

Use repository-relative paths and symbols, qualified as `<repo>:<path>#<symbol>` across repositories. Use immutable source links when useful; avoid machine-local paths in the delivered document.

## Build the two reading layers

Follow destination conventions. Adapt the [feature template](../assets/design-document-template.md) as needed and remove comments, placeholders and irrelevant sections. For a short decision, use the [concise ADR](../examples/concise-adr.md) as a structural example.

**Overview.** Help a new engineer understand the problem, scope, terms, proposed or accepted decision, deciding constraints, workflow, benefits, costs and adoption risks. Identify the approver only if established. Keep the overview and the canonical decision or authoritative ADR link in the primary document.

**Architectural reference.** Give maintainers the evidence needed to trace behavior through components, contracts, state changes and recovery. Cover operational, security, performance, migration and rollout concerns where they affect the decision. Separate implemented guarantees from planned contracts and validation. If a companion holds technical detail, link both ways and keep the rationale in one place.

For primary Markdown, merge the [discovery marker](discovery-metadata.md) into existing metadata. Point to the single source inventory and applicable review sections, including companion sections. Supporting documents link back to the primary. If frontmatter is prohibited, omit the marker and disclose the discovery limitation.

## Support implementation review

For substantial or cross-component designs, connect these elements by stable IDs or links.

- **Review map** — Group by behavior. Identify reading order, purpose, entry files and symbols, dependencies, verification points and units that need joint review.
- **Critical invariants** — State the condition, scope, lifecycle boundary, responsible component, enforcement evidence and observable consequence of failure. Label requirements, assumptions and missing evidence.
- **Integration scenarios** — Follow representative interactions across units, including consequential failure and recovery. Give starting state, trigger, ordering, expected result, responsible components, linked invariants and actual or planned checks.

A proposal may describe planned components without inventing paths or results. A small ADR can omit immaterial detail. Reuse definitions through the [handoff contract](review-handoff.md). The [PR review](../../review-large-pr/SKILL.md) owns reviewer assignments, source comparisons, dispositions, scenario deltas, findings and rerun history. Design authoring alone requires no PR review.

## Make decisions assessable and maintainable

Explain status, context, decision, rationale, alternatives and consequences. Compare credible options, including retaining the current approach where relevant, against the same material constraints. Label present analysis separately from documented historical considerations.

State which assumptions would change the choice, how reversible it is and what evidence would warrant reconsideration. Distinguish measured limits from proposed thresholds and unknowns.

Record who maintains the design when known and what triggers a refresh. Update current facts and baselines without rewriting historical rationale. Preserve dates and links. For a changed choice, use a superseding decision unless repository policy or the user directs otherwise.

## Validate and deliver

Review meaning before relying on automation: the primary overview must stand alone; the decision must follow from its criteria and evidence; the two layers must complement each other; historical decisions, observed behavior, proposals, and gaps must remain distinct. Check diagrams and references against the actual source snapshots and review the final diff.

When a review map is included, trace its entry points to the stated sources, check invariant/scenario links, and verify that the scenarios cover the consequential interactions between units. Confirm enforcement and test claims directly; mark proposed or missing evidence explicitly. These are semantic checks, not requirements for literal headings or a fixed number of rows.

For Markdown, run the bundled structural validator in a Python environment with dependencies from [scripts/requirements.txt](../scripts/requirements.txt). If needed, create a temporary virtual environment and install with `python -m pip install -r <skill-dir>/scripts/requirements.txt`; do not change the system Python environment.

```bash
python <skill-dir>/scripts/validate_design_document.py <document> --project-root <destination-root> --require-discovery-metadata [--companion <path>]
```

It checks document containment, titles, primary metadata and overview placement, discovery metadata and its navigation targets, reference/evidence sections, template leftovers, and local Markdown links. Omit `--require-discovery-metadata` only for legacy documents or destinations that prohibit frontmatter; present markers are still checked. Place decision, implementation and deployment status, decision date, last verified time with timezone, source roots and source baseline in a table, list or YAML header before the first H2. Use `Unknown` for an unsupported decision date. For different repository names, map roles explicitly, for example `--section 'overview=Context' --section 'reference=Technical design' --section 'evidence=Evidence and caveats'`. Use `--help` for metadata aliases and anchor options. Unsupported formats require the repository or destination's own checks; a skip is not successful validation.

Fix errors and review warnings; `--strict` makes warnings fail. Run applicable repository documentation, link, and rendering checks. Structural success does **not** establish factual correctness, approval, deployment, source-to-claim coverage, snapshot identity, or sound rationale. Check those directly. Renderer-specific anchors can be delegated with `--anchors skip` only when separately checked with the destination renderer; report that limitation.

When maintaining this skill's validator or template, run `python <skill-dir>/scripts/test_validate_design_document.py` for the document regression suite.

Verify the artifact at its requested destination. Report its path, source roots and exact baselines, verification time, checks, material gaps, and requested delivery actions completed. Include only intended changes in Git delivery.

Record the lead and any delegated handoffs. Detailed model/effort telemetry is optional; supplied observations must distinguish requested settings from runtime confirmation. Missing metadata does not block a source-grounded document. Model preference cannot replace semantic or structural validation.

Before external publication, determine the audience and visibility and remove secrets, personal/customer data, sensitive evidence, and internal-only detail the destination should not expose. Request confirmation if visibility or sensitivity remains materially uncertain. Follow destination conventions and verify the published result.
