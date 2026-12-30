# xojer design notes

These design notes explain why xojer keeps its spring map report sorted, small and free of runtime dependencies.

Goals: spring map for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
