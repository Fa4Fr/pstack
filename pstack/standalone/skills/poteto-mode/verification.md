# Verify the candidate independently

## Coordinator

1. Freeze the exact base and candidate revisions, tested artifact identity, relevant dependencies, author and all contributors. Inspect the full diff including tests, generated files and build settings. If the worktree is dirty, label preliminary findings and withhold the final verdict. A branch name or self-report cannot identify a tested build.
2. Before assigning review, record the acceptance criteria, project-specific required checks, affected neighbors, and risk. Treat changes to verification, access boundaries, irreversible data operations, shared execution state or release gates as high risk. Follow any stricter host triggers. When uncertain, use high risk. Never downgrade risk to match available capacity.
3. Assign two lanes. For standard changes one independent reviewer may cover both in separate reports. For high risk use two different reviewers. Exclude every author and contributor. When allowed, start fresh read-only reviewers concurrently. If they cannot be started, hand off to independent sessions using `playbooks/handoff.md`. A requester of one narrow review receives findings for that scope only.
4. Send each reviewer the following brief populated with actual values. Keep review conclusions independent. Do not feed one reviewer the other's findings before both report.

> Review only the assigned lane on this base, head and artifact. Read the host rules, this procedure and the named project verification guide. Here are the original request, agreed criteria, risk, changed surfaces, necessary commands, environment limits and your own evidence location. Inspect the complete change and derive expected results independently. Do not edit the candidate, delegate work, waive checks or merge. Return your identity, lane, base, head, artifact, each claim and reproduction procedure with expected and observed behavior, evidence, result, all open concerns and your verdict.

## Reviewers

Verify identities against the checkout and artifact before and after the checks. Use only permitted isolated fixtures. A reviewer's proof is their own observation, not a quotation from the implementation report.

### behavior

Drive the actual interface against a representative success case and a meaningful failure or boundary case. Verify an externally observable result, including persisted state or downstream effects when applicable. Reproduce the original symptom if fixing a bug. Exercise changed contracts across the affected boundary. Check an untouched neighbor for regressions. For a metric, verify the workload, exclusions and variance. Record which cases could not run and why.

### quality

- **Code:** Trace the changed decision and error paths. Look for missed callers, ignored failures, duplicate effects on retry, stale assumptions and leaked resources. For a consequential finding show the path and an input that triggers it.
- **Tests:** Compare removed, skipped and modified coverage against the base. Show how a plausible wrong result would be detected. Use a negative control in an isolated fixture where possible. Check that the oracle does not repeat the implementation. A passing test that never executes the changed behavior is a gap.
- **Architecture:** Follow the next similar extension through the touched boundaries. Identify duplicate ownership, new unrelated edits, hidden dependencies, shared mutable resources and new serial steps. Check against approved design and feedback budgets. Show concrete impact rather than blocking on style preference.
- **Gate integrity:** Inspect changed test selectors, workflow conditions, permission assumptions and thresholds. Verify the gate rejects an invalid case with independent evidence. A weakened gate requires a separate authorized decision.

## Consolidate

Use the host evidence format. Mark each check pass, fail or pending. A confirmed violation fails the candidate. Missing evidence, an untested requirement, a conflicting observation, an interrupted check or an unresolved finding prevents a pass. Separate unrelated improvement ideas from blocking defects. Cite the exact affected path, consequence and reproduction for every blocker.

The coordinator checks the revision again, opens the evidence, compares results with criteria, and resolves conflicting claims by reproducing them. Do not vote away a failure or manufacture a missing lane. If a reviewer drops out, reassign only the missing work within budget. A replacement must verify the same candidate independently.

Pass only when both lanes and all required host checks pass for this exact candidate with no unresolved issues. Return defects to the owner, preserving the failing evidence. Every candidate change, including a test adjustment, requires a new verdict. If only dependencies or the target base changed, check the resulting combination before claiming readiness. Report the first blocker or the verified scope under the host's communication rules.
