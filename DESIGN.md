# naquz design notes

These design notes explain why naquz keeps its page report report sorted, small and free of runtime dependencies.

Goals: page report for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Comments can hide parts of a statement from naive splitters, so the parser treats that case explicitly.
