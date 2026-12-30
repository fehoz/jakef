# wurik design notes

These design notes explain why wurik keeps its sci diff report sorted, small and free of runtime dependencies.

Goals: sci diff for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Mixed line endings appear when files are concatenated, so the parser treats that case explicitly.
