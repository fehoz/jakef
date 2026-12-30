# dafaj design notes

These design notes explain why dafaj keeps its type count report sorted, small and free of runtime dependencies.

Scope: type count for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- RFC 4180 is followed loosely; quoted newlines inside fields are common, so the parser treats that case explicitly.
