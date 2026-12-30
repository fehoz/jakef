# xumav design notes

These design notes explain why xumav keeps its wal audit report sorted, small and free of runtime dependencies.

Scope: wal audit for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
