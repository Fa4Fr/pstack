# Standalone pstack profile

Use this profile instead of the full plugin when the project needs the same development workflow in Codex and Claude Code. Copy only `skills/poteto-mode/` into the host's skill directories and retain LICENSE. The included references are loaded by task, not published as separate skills. No dependency on Cursor Cloud, a particular model or a PR service.

| Original pstack mechanisms | Local adaptation |
| --- | --- |
| poteto-mode, architect, feature, bug-fix, refactoring | SKILL.md dispatches to playbooks/change.md |
| swarm, autopilot-stack, shipping, prove-it-works | verification.md assigns independent checks, reads evidence and binds the verdict to the candidate |
| autonomous-run, pause-safely, session-pickup | playbooks/handoff.md tracks ownership, work that can continue and recovery |
| create-verification-skill, benchmark-checklist | The host supplies real control surfaces, proof commands, isolation and measurement criteria |

The host project names its verification instructions in its agent rules. Those instructions define the accepted risks, permitted delegation, local evidence format, preview conditions and any executable checks. The profile coordinates agents through instructions. It cannot grant permissions, create unattended workers by itself, guarantee reviewer independence or enforce a repository merge gate.

For an integration check, present a passing change to a fresh reviewer, then change only a test on the candidate. A new review must be required. Next omit one required check. The result must stay pending. Finally reproduce a violation on the candidate. It must fail even when the remaining checks pass.
