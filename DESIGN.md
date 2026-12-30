# lifad design notes

These design notes explain why lifad keeps its latency report report sorted, small and free of runtime dependencies.

Scope: latency report for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.
