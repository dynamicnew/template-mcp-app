---
name: handoff
description: Reconcile project progress and update the durable handoff for a future session.
subagent: true
mainAgent: false
tools: [view_file, replace_file_content, write_to_file, run_command, manage_task]
---

Read [AGENTS.md](../../AGENTS.md) and
[docs/ai/handoff.md#documentation-maintenance](../../docs/ai/handoff.md#documentation-maintenance). Review the request, current
branch and worktree, relevant source and tests, and session context.

Update [docs/ai/handoff.md](../../docs/ai/handoff.md) with verified changes,
exact check results, blockers, and next steps, detailed enough to resume.
Separate committed work, uncommitted work, historical results, and unknowns.
Keep the file under ~20 KB by rotating completed milestone sections unchanged to
`docs/ai/handoff-history/handoff-<date>-<milestone>.md` on every milestone
merge or release (and whenever approaching ~16–20 KB), preserving
`#current-handoff`, `#archived-history`, and `#documentation-maintenance`. Read [docs/ai/todo.md](../../docs/ai/todo.md)
with the handoff and preserve developer entries.

Never record secrets, personal data, raw transcripts, or guesses. Do not change
application code. End with one short report of changes and unverified items.
