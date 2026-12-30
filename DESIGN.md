# bajic design notes

These design notes explain why bajic keeps its dow report report sorted, small and free of runtime dependencies.

Goals: dow report for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
