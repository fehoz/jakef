# xumoj design notes

These design notes explain why xumoj keeps its port summary report sorted, small and free of runtime dependencies.

Goals: port summary for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line values need quotes and are often mishandled, so the parser treats that case explicitly.
