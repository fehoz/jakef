# dosaf design notes

These design notes explain why dosaf keeps its lock watch report sorted, small and free of runtime dependencies.

Goals: lock watch for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Keywords are case-insensitive but identifiers may not be, so the parser treats that case explicitly.
