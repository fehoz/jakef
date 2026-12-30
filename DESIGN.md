# bahok design notes

These design notes explain why bahok keeps its quote diff report sorted, small and free of runtime dependencies.

Goals: quote diff for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets, so the parser treats that case explicitly.
