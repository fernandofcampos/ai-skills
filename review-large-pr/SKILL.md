---
name: review-large-pr
description: Review a large or complex PR, perform a requested deep review, or resume one after code or requirements change. Use ordinary review for routine small PRs.
---

# Review a large PR

Identify regressions across the whole change. Deliver impact-ranked findings, a verdict for the inspected revisions and a portable evidence record. Keep source read-only and review local unless authorized otherwise.

**Assigned reviewer** — Investigate only your question at the supplied revisions. Return paths, symbols, evidence, conclusions and gaps to the lead. Leave the canonical record and verdict to that lead.

## Lead workflow

**Resume** from the prior report. For a saved run, use `check <run.json>` to locate open work. Refresh accepted criteria even at the same head. Preserve the prior verdict, reopen affected paths and consumers, and justify reused evidence. Changed revisions need a new inventory. [Reassessment](references/review-completion.md)

**Start** from repository guidance and exact target base and head. Preserve dirty work with Git object reads or an isolated checkout. Record each comparison and integration boundary for [multiple repositories](references/checkpoint-records.md).

```bash
python3 <skill-dir>/scripts/review_run.py start --repo <checkout> --base <target-base> --head <head> --output <new-folder-outside-checkout>
```

Keep the designated lead. Use [saved preferences](../document-feature-design/references/model-policy.md) for assignments. [Diagnostics](references/run-record.md) are optional.

## Verify behavior

Read linked requirements and material discussions. Pin authority and content. Reuse applicable designs. Record small gaps locally and use the companion design skill for material gaps. [Architecture and delegation](references/full-review-workflow.md)

Trace a supported input from caller to observable result at base and head. Test the strongest alternative explanation against the actual guards, unchanged consumers or a control. Distinguish introduced defects, pre-existing issues and uncertain intent. [Sources and validation](references/review-foundations.md)

Use [assess](references/quickstart.md) for depth and validation. Mechanical volume alone permits standard review. Substantial interactions, consequential uncertainty or an explicit deep request require [primary and separate challenge passes](references/behavioral-depth.md) per critical boundary. Verify both and disclose independence limits.

Save each verified pass with `record` or a batch `checkpoint`. Map each path to a locator and conclusion. Reconcile integration, unread regions and unresolved questions. Refresh material criteria and remote revisions where available. Fill the report before packaging.

```bash
python3 <skill-dir>/scripts/review_run.py finish <review-folder>/run.json
```

Give each finding's trigger, consequence and location, or state that no defects were found within the verified scope. Link the verified report, distinguishing existing tests from independent checks. If blocked, finish unaffected work and state exactly what remains unverified. [Partial reviews and delivery](references/durable-delivery.md)
