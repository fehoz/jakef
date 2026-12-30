# puwak design notes

These design notes explain why puwak keeps its cron report report sorted, small and free of runtime dependencies.

Scope: cron report for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Daylight-saving transitions can skip or repeat a scheduled hour, so the parser treats that case explicitly.
