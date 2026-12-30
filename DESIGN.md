# qoboc design notes

These design notes explain why qoboc keeps its err diff report sorted, small and free of runtime dependencies.

Scope: err diff for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones are often implied rather than written, so the parser treats that case explicitly.
