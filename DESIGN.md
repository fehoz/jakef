# xupux design notes

These design notes explain why xupux keeps its lease scan report sorted, small and free of runtime dependencies.

Scope: lease scan for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Daylight-saving transitions can skip or repeat a scheduled hour, so the parser treats that case explicitly.
