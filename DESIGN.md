# xaluh design notes

These design notes explain why xaluh keeps its jitter fix report sorted, small and free of runtime dependencies.

Goals: jitter fix for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
