# qados design notes

These design notes explain why qados keeps its trigger diff report sorted, small and free of runtime dependencies.

Goals: trigger diff for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A trailing semicolon is optional in some clients and required in others, so the parser treats that case explicitly.
