# bucuz design notes

These design notes explain why bucuz keeps its err trace report sorted, small and free of runtime dependencies.

Goals: err trace for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.
