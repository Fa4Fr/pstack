# Coordinate, pause, resume

Use the project's existing handoff location or the current task's private record. Do not start a service, create a public issue or send an external message to track progress without permission.

## Dispatch

1. Inventory the authorized work, stop conditions, available budget and dependencies. For each unit record its owner, baseline, allowed writes, required contracts, exit check and current state. Separate independent write targets before considering locks. If a necessary interface is undecided, pause only its consumers.
2. Use available, authorized local agent tools. In Codex use the subagent tool when permitted. In Claude Code use the Agent tool when permitted. If unavailable, handle authorized owner work serially and prepare a separate review handoff. No fictitious background work.
3. Give each worker a standalone brief with project rules, role, paths, baseline, relevant prior decisions, observable goal, constraints, evidence location and expected response. Include the exact path to the skill and the applicable playbook. Workers do not recursively delegate or extend scope.
4. Start independent tasks together within resource limits. Measure progress through completed checks or observable artifacts. Confirm a worker actually stopped before reassigning its write targets. Use foreground checks when a background completion cannot wake the worker. If a prerequisite repeatedly fails, suspend affected launches, retain evidence and investigate before retrying.

## Handoff record

Update after each verified unit, failed gate, decision or ownership change. Record facts the next agent cannot safely infer.

- Goal, accepted scope, outstanding restrictions and remaining budget.
- Base, candidate, artifact, owner, writes in progress and dependencies.
- Last observed check, evidence reference, review status by lane, next safe action.
- Decisions still needed in dependency order, each with a concrete consequence and recommendation. Remove obsolete questions as decisions arrive.

Keep secrets and raw private payloads out of handoffs. Persist only where permitted. If the record would disappear with the session, explicitly flag that limitation.

## Resume

Read prior evidence and inspect current files, revision, checks and live workers before claiming work. Reconcile what actually landed against the plan. Preserve unrelated edits. Route changed candidates through a fresh review. Continue unaffected work while the user is away. Follow the host's communication policy when presenting decisions. Stop at scope completion, missing authority, exhausted budget or a genuine blocker.
