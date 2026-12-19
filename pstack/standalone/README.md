# Standalone verification profile

A small fork of Poteto's pstack for a repository shared by Codex and Claude Code. Install only the contents of this profile's skills directory in the project's skill directories. Keep LICENSE with redistributed copies. The upstream Cursor plugin and its generated adapter are separate distributions. Installing those alongside this profile duplicates commands.

The profile adapts poteto-mode, architect, autopilot-stack, and the pstack principles for verifiable units, behavior tests, root causes, measurement and proof. It has no model pins, plugin dependencies, background timers, automatic publishing or implicit permission to land changes.

The host project supplies scope, permissions, communication rules, verification criteria and any preview policy. Only load the verification procedure for a change that needs evidence. Test the same revision and dependencies that will actually be used.
