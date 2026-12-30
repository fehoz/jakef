# cipop design notes

These design notes explain why cipop keeps its fts fix report sorted, small and free of runtime dependencies.

Goals: fts fix for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Comments can hide parts of a statement from naive splitters, so the parser treats that case explicitly.
