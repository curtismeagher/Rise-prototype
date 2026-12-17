# Testing and Acceptance Standards

## General
Every task must have observable acceptance criteria. Tests should match the risk and scope of the change.

## Minimum workflow
1. Identify the relevant test, lint, type-check, build, import, or validation commands.
2. Run focused checks first.
3. Run broader checks when practical and relevant.
4. Inspect the final diff for accidental changes.
5. Report exact commands and outcomes.

## Interactive applications and games
Where relevant, verify:
- The project opens/imports in the target engine or runtime.
- Changed scenes/resources load without errors.
- Core interaction works in the intended flow.
- Collision, navigation, animation, UI, audio, and state transitions affected by the task behave correctly.
- Restart, save/load, and failure/recovery paths remain valid when affected.
- Performance and memory implications are considered for substantial content.

## Evidence
Separate:
- Passed: actually executed and passed.
- Failed: actually executed and failed.
- Not run: not executed, with reason.
- Manual verification required: exact steps the owner must perform.

A successful script parse or static check does not prove the complete feature works in the running application.
