# pstack in Codex

Read the adjacent `local.md` for shared source paths, host overrides, verification and handoffs. Use the actual tool inventory and argument schemas of this session. The names below describe mappings when those tools are available. Keep the requested outcome visible if a mapping is missing.

| Cursor operation | Codex equivalent |
| --- | --- |
| Read, Grep, Glob | Use the available file tools or `exec_command` with an explicit working directory and scoped `rg`, `rg --files` or `git show`. |
| Edit, Write | Use `apply_patch` on authorized files. Inspect the diff against the designated base and check new files separately. |
| Shell, long command | Use `exec_command`. For a yielded process, collect its output and exit status with `write_stdin` using the session ID. Keep worker tests in the foreground when completion cannot wake the worker. |
| Skill, slash command, playbook | Read the matching source per `local.md`. Follow nested calls. Preserve the skill's checks. |
| Todolist | Use an offered planning tool or keep the checklist in the authorized task record. |
| AskQuestion | Route unresolved decisions to the coordinator. Use the permitted question tool or direct dialogue with the operator. |
| Task, Project worker | When authorized, use `spawn_agent` with a unique task name, self-contained message and `fork_turns: "none"` where supported. Apply the full local role brief. |
| Model, effort | Use only permitted options supported by this session. Omit unsupported overrides. Record substitutions. If independent model families are required, repeated calls to one family cannot satisfy the requirement. |
| Read-only reviewer | Explicitly forbid candidate edits. Use read-only controls if offered. Compare the candidate and working tree before and after. Never claim a prompt enforces a sandbox. |
| Cloud base, attachments | Supply verified checkout path, base commit and permitted file paths. A fresh agent can share the parent's filesystem and default working directory. Require explicit paths in every command. |
| Background, status, follow-up | Track the returned agent ID. Use `list_agents`, `wait_agent` and messages when available. `send_message` may not wake an idle agent. Use `followup_task` only for an authorized same-task continuation that requires prior state. |
| Stop or replace | Use `interrupt_agent` only when authorized. Check that the writer and its processes have stopped. Recover from the recorded checkout per `local.md`. |
| Cursor-specific service, PR, automation | Use an equivalent permitted host facility with the same evidence and approval boundaries. If unavailable, identify the affected step and hold its dependents. |

Never infer a grant to spawn from available tools. If delegation is unavailable, do only the work the current role may perform. Hand off outstanding roles for independent execution. Distinguish a worker's report, actual verified state, and permission to publish.
