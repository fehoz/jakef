# woxet design notes

These design notes explain why woxet keeps its view diff report sorted, small and free of runtime dependencies.

Goals: view diff for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
