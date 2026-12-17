# Development Protocol

## Before work
1. Confirm the repository and current branch.
2. Read this handbook and the project's own README and relevant documentation.
3. Inspect the existing implementation before proposing or creating replacements.
4. Read the current task, decisions, known issues, and latest handoff.
5. Identify dependencies, risks, acceptance criteria, and the smallest safe implementation slice.

## Plan
For non-trivial work, state:
- Intended outcome and scope.
- Files/systems likely to change.
- Existing systems to reuse.
- Risks and compatibility considerations.
- Tests and acceptance criteria.
- Any decision that requires owner approval.

Do not turn a narrow task into an unsolicited rewrite.

## Implement
- Make focused, incremental changes.
- Preserve existing working behavior unless the task explicitly changes it.
- Follow project-specific architecture and style standards over generic preferences.
- Avoid duplicate systems, speculative abstractions, and unnecessary dependencies.
- Keep secrets, credentials, personal data, and local machine configuration out of commits.
- Update relevant documentation and tests alongside implementation.

## Verify
Run the most relevant available checks. Report exact commands, results, and limitations. If a test cannot be run, say so plainly and provide the reason. Do not report an untested change as verified.

## Finish
Update task status, changelog, and handoff records as appropriate. Summarize changed files, behavior, test evidence, remaining work, and risks. Leave the repository in a clear state for another developer.

## When blocked
Do not guess at missing requirements that could materially change the result. Ask the owner one focused question, or document the blocker and stop safely.
