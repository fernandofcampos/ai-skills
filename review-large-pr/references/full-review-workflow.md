# Complete review workflow

For an earlier verdict, start with [reassessment](review-completion.md#resume-after-changes-and-deliver-a-verdict). Assigned reviewers follow their question and return evidence to the designated lead.

## Prepare architectural context automatically

At the pinned head, inspect supplied or linked designs and added, edited or renamed Markdown files for the top-level YAML key `document_feature_design`. If needed, search established documentation locations for that key. A match inside an example has no authority.

Follow the [discovery pointers](../../document-feature-design/references/discovery-metadata.md) to the overview, inventory, review map, invariants and scenarios. Compare scope, baselines, entry points and a representative path against the change. Combine relevant designs when necessary. An older baseline can still apply. If pointers are absent, broken or unsupported, assess unmarked ADRs, specifications and previous review context directly.

Record source identity, revision or blob, applicability and gaps. Take the smallest action that explains the behavior under review.

- **Applicable design** — Link its definitions and proceed. Skip broader discovery, regeneration and repeated design validation. Verify linked requirements and code independently.
- **Small descriptive gap** — Record the question, observed path, assumptions and limits in a provisional paragraph. Keep it distinct from accepted intent.
- **Material gap or stale description** — Use [document-feature-design](../../document-feature-design/SKILL.md) within this review to draft the missing context, refresh a review-local draft or supplement a canonical design. Preserve accepted rationale. Identify changes to the map, invariants and scenarios. Investigate conflicts with requirements as possible defects or unresolved decisions.

Keep drafts beside the review record outside tracked source unless edits are authorized. If the companion is unavailable or new documents are prohibited, record provisional context and its limits in the review. Continue work unaffected by missing evidence.

For an assigned author, supply the lead, role, skill path, scope, pinned sources, authoritative links, gaps, destination and validation plan. The lead checks the returned claims, structural validation and limitations before reuse.

## Establish the whole-change model

Evaluate the final combined diff. Separate mechanical changes from behavioral ones. For each relevant contract, identify what must hold before and after the change and which component enforces it. Account for all changed paths and relevant unchanged callers and dependencies. Follow contracts across file boundaries.

Use the [handoff contract](../../document-feature-design/references/review-handoff.md) to link existing definitions. Add questions, evidence and dispositions to the review record. Define new units only for changed or uncovered behavior. Context preparation alone earns no coverage.

Record depth and rationale from the actual behavior. Choose `deep` for substantial interacting changes, very large behavioral changes, consequential uncertainty across boundaries, an inadequate earlier investigation or an explicit deep request. Compact changes can qualify. Mechanical scale alone allows `standard`. Apply the [primary and challenge requirements](behavioral-depth.md) to every critical boundary in a deep review.

## Delegate selectively under one lead

After pinning the inventory and establishing context, assign focused reviewers when independent investigation would materially improve focus or elapsed time. This skill requests such delegation where permitted. Keep tightly connected reasoning, small follow-ups and conflicting shared writes sequential. Respect available capacity and user limits. Record the decision, rationale, [requested settings](../../document-feature-design/references/model-policy.md) and available execution evidence.

Give each independent question one primary owner. Overlap only for a specific reason such as challenging a critical assumption. Include the following in a fresh assignment.

- Role, lead, skill path, before/after behavior, repositories and exact target base, comparison base and head.
- Neutral question, unit IDs, authoritative sources, requirements assessment, invariants, scenarios and dependencies.
- Validation plan, environment readiness, test ownership, distinct scratch destination and next evidence checkpoint. Isolate conflicting test writes.

Reviewers follow relevant callers, flag overlap and return each [verified batch](../assets/behavioral-investigation-template.md) before moving on. Include snapshot, units, paths and symbols, scenarios, proposed dispositions, evidence locators, conclusions, checks by category, candidate triggers and consequences, assumptions, unread regions and unresolved hypotheses. Leave whole-review preparation and further delegation to the lead.

The lead owns the canonical record. While reviewers work, trace the primary flow and cross-unit scenarios, resolve dependencies and cover unassigned areas. Verify handoff revisions and evidence as they arrive. Complete or reassign unfinished work, preserving valid checkpoints. Report any remaining gaps. Reconcile conflicting conclusions against the sources and deduplicate findings by root cause and impact.

## Review units and their interactions

The lead directly checks interactions even when every individual unit appears sound. Trace the relevant success, failure, interruption, recovery and compatibility paths across changed units and unchanged consumers. Link scenario definitions and record actual variants, invariant outcomes and independent evidence. Supply missing starting state, event order, expected effects and responsible components.

For stateful flows, compare relevant cold, warm, restart or dependency-recovery cases. Check both safe rejection and eventual progress. Identify who refreshes unavailable state, what wakes retries, whether unrelated traffic is needed and what happens to retained work. A passing component test can leave these questions open.

Save findings, evidence, unresolved questions and the next step before switching context. Reassess any evidence from a different snapshot before using it.
