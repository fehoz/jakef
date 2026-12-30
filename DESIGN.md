# jagul design notes

These design notes explain why jagul keeps its dup watch report sorted, small and free of runtime dependencies.

Scope: dup watch for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- RFC 4180 is followed loosely; quoted newlines inside fields are common, so the parser treats that case explicitly.
