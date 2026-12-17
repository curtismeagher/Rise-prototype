# Decisions, Authority, and Approval Boundaries

## Owner approval required
Obtain explicit approval before:
- Changing the product's core direction, scope, or user experience.
- Replacing or restructuring major architecture.
- Changing established visual/art direction or production standards.
- Introducing significant dependencies, services, recurring costs, or licensing obligations.
- Changing public APIs, data schemas, save formats, migrations, or compatibility guarantees.
- Deleting, overwriting, or bulk-moving important project files or assets.
- Publishing, deploying, releasing, or taking external actions on the owner's behalf.

## Normal implementation discretion
Within an approved task, the assigned developer may make small, reversible implementation choices that preserve requirements and architecture. Document meaningful choices.

## Decision records
Record durable decisions in the project's `DECISIONS.md` (or existing equivalent), including:
- Decision and date.
- Context/problem.
- Options considered.
- Chosen approach and rationale.
- Consequences/trade-offs.
- Approver and status.

## Disagreement
If AIs disagree, present the concrete options, evidence, risks, and recommendation to the owner. Do not silently combine incompatible approaches or treat model consensus as owner approval.
