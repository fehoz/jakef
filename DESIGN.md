# wefit design notes

These design notes explain why wefit keeps its width audit report sorted, small and free of runtime dependencies.

Goals: width audit for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets, so the parser treats that case explicitly.
