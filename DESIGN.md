# basir design notes

These design notes explain why basir keeps its ansi stats report sorted, small and free of runtime dependencies.

Scope: ansi stats for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones are often implied rather than written, so the parser treats that case explicitly.
