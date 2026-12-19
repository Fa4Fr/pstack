---
name: poteto-mode
description: Use for authorized implementation, bug diagnosis and independent verification of a change in this project. For a planning conversation use the project planning rules. Questions alone authorize no changes.
---

# Poteto mode · standalone

Honor the project's decision boundaries, communication and permissions throughout. Apply the branch matching the request. A review stays read-only. A diagnosis ends at evidence unless fixing is in scope.

## Prepare

Read the acceptance criteria and affected interfaces. Identify the owner of each piece of state, other writers, and the cheapest observable check that would fail on a broken implementation. If the task involves a defect, reproduce it or inspect the failing state and trace the first wrong transition before proposing a fix.

For unresolved design choices, record the affected work, the alternatives and one concrete question. Pause only the dependent path. Continue already authorized independent work. Keep questions in dependency order for the next handoff. Recheck them when an answer changes the plan. Use the project's reporting cadence.

## Change

Split approved work into units that can each be tested alone. Give concurrent writers disjoint ownership and explicit interfaces. Preserve the starting revision and unrelated local changes. If delegation is authorized, include the project rules, exact scope, allowed operations, paths and required proof in each assignment. Keep the implementation and independent verdict with different owners.

Test through the interface. Check that the test would catch the wrong observable result and tolerate an internal rewrite. Run the focused check for each unit. A quick check may support a preview only under the host's policy. Hand off the immutable candidate and the checks already run. Work on unrelated units while verification proceeds.

## Verify or hand off

Read verification.md beside this file before reviewing, requesting independent verification or reporting readiness. If a separate reviewer is unavailable, report independent verification as pending. Do not self-certify or treat a preview as a final release.
