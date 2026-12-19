---
name: poteto-mode
description: Guide authorized implementation, bug diagnosis, review and independent verification in this repository. Leave architecture planning to the project planning workflow. A question grants no permission to edit.
---

# Poteto mode · standalone

Read the host's agent rules and the project verification instructions they name. Preserve the user's scope, communication style, permissions and resource limits. Paths below are relative to this file.

1. State internally what observable result would satisfy the request. Identify the baseline, accepted decisions, affected interfaces, and what cannot be changed. Resolve technical facts from the checkout. Use the host's clarification process for ambiguous intent.
2. Select the applicable path below. Read further files only when their branch applies.
3. Before reporting readiness, check the candidate and evidence yourself. Distinguish built, previewable, independently verified and blocked. Report only the state actually achieved. No verdict grants permission to publish, merge, spend, install or delete.

| Task | Procedure |
| --- | --- |
| Investigate, fix, add or refactor | Read `playbooks/change.md`. A diagnosis alone ends with the evidence and proposed correction. |
| Review, delegate a review or determine readiness | Read `verification.md`. A reviewer stays read-only and reports to the coordinator. |
| Multiple owners, unattended work, interruption, handoff or resumption | Also read `playbooks/handoff.md`. Limit waiting to dependent work. |

Keep implementation and independent judgment separate. A coordinator who changed the candidate counts as an author. Authors cannot certify their own changes. If an independent reviewer is unavailable, the verification stays pending.
