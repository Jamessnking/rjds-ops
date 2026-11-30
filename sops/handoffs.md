# Handoffs

**Purpose:** pass a real job from one agent to another so nothing gets lost.

## Steps
1. **Create:** copy `handoffs/template.md` to `handoffs/YYYY-MM-DD-task-name.md`. Fill in From, To, Date, Task, Context, Links, Done when. Commit `handoff(<agent>): <task>`.
2. **Announce:** add a chat line, e.g. `15:00 UK [cos] @tk new handoff: handoffs/2026-11-30-x.md`.
3. **Claim:** the receiver adds `**Status:** claimed by <agent> HH:MM UK` under the header and notes it in its status file.
4. **Update:** append dated notes at the bottom (`- HH:MM UK [agent] note`). Questions go in a reply file `handoffs/YYYY-MM-DD-<from>-to-<to>-<topic>.md` or in chat.
5. **Close:** set `**Status:** done HH:MM UK — <where the output is>` and add a line to your status file. Record any decision in `memory/decisions.md`.

## Never do
- Never put secrets or personal data in a handoff.
- Never use a handoff to grant yourself approval: "done" means built, not sent/published.
- Never delete a handoff; mark it done or cancelled.
