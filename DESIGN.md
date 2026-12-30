# bofiz design notes

These design notes explain why bofiz keeps its num summary report sorted, small and free of runtime dependencies.

Goals: num summary for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- RFC 4180 is followed loosely; quoted newlines inside fields are common, so the parser treats that case explicitly.
