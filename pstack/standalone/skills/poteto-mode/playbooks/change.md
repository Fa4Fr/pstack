# Plan and prove a change

## Before editing

Trace a real input through its consumers to the externally visible effect. Identify the state owner, writes, readers, failure path and relevant project decisions. For each requirement, record the observable outcome, a way to disprove it, and which check belongs to the owner or the independent reviewer. Reuse an existing check if it covers that exact claim. Identify required checks before observing results.

If a change crosses a component boundary, compare the proposed interface to the smallest alternative that preserves the contract. Name who must now understand or change what. Hold decisions reserved to the user. Continue only approved, independent work.

## Pick the matching branch

- **Defect:** Reproduce on the reported surface or inspect the actual failing state. Compare competing explanations and isolate the first wrong transition. Separate the trigger from the underlying fault. With fix approval, exercise the reproducer before and after the change and check another caller with the same risk.
- **Feature:** Trace one user-visible outcome through a thin, testable path first. Check invalid input or interruption as appropriate. Confirm downstream consumers observe the intended result.
- **Refactor:** Establish baseline behavior with representative inputs. Compare before and after through the same public boundary. Check old and new callers, stored data and side effects. Keep intentional behavior changes explicit.
- **Measurement:** Define the metric, units, comparison case, repetitions and decision threshold. Record actual sample counts and spread. Check equivalent work, cache state, contention, resource consumption and failures before attributing an effect.

## Implementation and preview

1. Sequence the smallest independently testable units. Give each mutable artifact one writer. Prove each unit through a focused check before dependent work.
2. When practical, show a regression test failing for the intended reason before the fix. Derive expected values from the requirement. A wrong output must fail and an internal rewrite preserving public behavior should still pass.
3. Inspect the complete diff against the authorized base. Remove unrelated edits of your own. Identify affected integrations, new dependencies and changes to checks or budgets. An author cannot silently weaken a gate to pass.
4. Under the host's preview policy, expose only the exact candidate that passed its required quick checks, with limitations clearly recorded. Independent review can proceed concurrently. Until the host permits promotion, keep preview results separate.
5. Give the coordinator the candidate identity, artifact location, agreed criteria, checks run, missing coverage and blockers. Use the independent procedure in `../verification.md`. Keep follow-up edits separate from the candidate under review.
