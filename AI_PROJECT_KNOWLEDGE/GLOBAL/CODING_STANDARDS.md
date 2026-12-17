# Cross-Project Coding Standards

These are baseline rules. Repository-specific standards, language conventions, engine versions, schemas, and architecture take precedence when documented.

- Inspect existing patterns before writing code.
- Prefer small, readable, maintainable changes over broad rewrites.
- Use clear names and keep functions/modules focused.
- Preserve public interfaces and data formats unless a change is explicitly required and approved.
- Validate inputs at system boundaries and handle errors explicitly.
- Avoid hard-coded secrets, machine-specific paths, unexplained magic values, and unnecessary dependencies.
- Do not silently change project configuration, dependency versions, serialization formats, save data, or build pipelines.
- Add or update tests for meaningful behavior changes.
- Keep comments useful and current; explain why when intent is not obvious.
- Remove temporary debugging code and generated clutter before completion.
- Do not reformat unrelated files or mix unrelated cleanup into a feature task.
- Follow the project's actual engine/framework version and APIs. Verify against repository files or authoritative documentation rather than guessing.
