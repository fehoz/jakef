# kerun design notes

These design notes explain why kerun keeps its eol sort report sorted, small and free of runtime dependencies.

Scope: eol sort for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets, so the parser treats that case explicitly.
