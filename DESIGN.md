# lifuv design notes

These design notes explain why lifuv keeps its skew summary report sorted, small and free of runtime dependencies.

Goals: skew summary for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
