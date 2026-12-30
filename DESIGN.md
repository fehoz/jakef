# nizer design notes

These design notes explain why nizer keeps its cadence diff report sorted, small and free of runtime dependencies.

Scope: cadence diff for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
