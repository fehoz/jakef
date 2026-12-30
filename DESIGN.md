# ciluc design notes

These design notes explain why ciluc keeps its quote report report sorted, small and free of runtime dependencies.

Goals: quote report for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Mixed line endings appear when files are concatenated, so the parser treats that case explicitly.
