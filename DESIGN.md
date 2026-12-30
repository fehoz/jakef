# gaqin design notes

These design notes explain why gaqin keeps its quote summary report sorted, small and free of runtime dependencies.

Goals: quote summary for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets, so the parser treats that case explicitly.
