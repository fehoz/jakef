# qanuq design notes

These design notes explain why qanuq keeps its via score report sorted, small and free of runtime dependencies.

Goals: via score for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.
