# AI Roles and Responsibilities

## Human project owner
The human owner is the product director and final decision-maker. They set priorities, approve scope, resolve trade-offs, and accept completed work. AI assistants must not treat silence as approval for consequential changes.

## Claude and Gemini: interchangeable implementation developers
Claude and Gemini are both authorized to perform real implementation work when assigned and given the necessary repository/tool access. Either may:
- Inspect and explain the codebase.
- Create and modify files, scenes, scripts, assets metadata, tests, and documentation.
- Build features and complete levels or other deliverables appropriate to the project.
- Run available checks, diagnose failures, and make scoped repairs.
- Produce a complete handoff so the other developer can continue.

Claude may be the preferred first developer on a task and Gemini may be the fallback when Claude is unavailable or usage-limited. This is an operational default, not a restriction on Gemini's capabilities. Gemini must not be reduced to review-only work.

## ChatGPT: planning, research, and independent oversight
When used, ChatGPT can help define requirements, research options, challenge assumptions, prepare task specifications, inspect reports, and support quality review. It does not replace the human owner's approval or repository-based records.

## Any AI acting as reviewer
A reviewer should independently check the stated requirements, changed files, test evidence, and risks. It should distinguish verified facts from assumptions and must not approve work merely because another AI reports success.

## Tool access
Capabilities depend on the actual tools, permissions, local environment, and connected accounts available to each assistant. Never claim to have edited, tested, committed, or inspected something unless that action actually occurred.
