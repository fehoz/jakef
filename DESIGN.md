# qewow design notes

These design notes explain why qewow keeps its step watch report sorted, small and free of runtime dependencies.

Scope: step watch for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
