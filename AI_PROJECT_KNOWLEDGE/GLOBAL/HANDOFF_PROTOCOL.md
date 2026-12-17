# AI Handoff Protocol

The repository is the shared memory. Chat transcripts are supplementary and must never be the only record of important project state.

## Required handoff
At the end of a task, create or update the project's `AI_HANDOFF.md` (or the designated handoff file) with:
1. Task ID and task title.
2. Status: not started, in progress, blocked, ready for review, or verified complete.
3. Objective and acceptance criteria.
4. Work completed.
5. Files created, modified, moved, or deleted.
6. Important implementation details and dependencies.
7. Tests/checks run, exact results, and checks not run.
8. Known bugs, risks, and unfinished work.
9. Decisions made and approvals received.
10. Exact recommended next steps.

## Taking over
The incoming AI must:
- Read the latest handoff and referenced task.
- Inspect the working tree and current branch.
- Verify that reported files and changes exist.
- Check for uncommitted or conflicting work.
- Continue from the actual repository state, not from assumptions.
- Preserve prior work unless the owner explicitly requests a reset.

## No false continuity
If context is missing, say what is unknown. Never invent completed work, test results, approvals, or file contents.

## Handoff between Claude and Gemini
Either may take over implementation. The outgoing developer must leave enough detail for the other to continue without requiring the outgoing model's private reasoning or conversation history.
