# fudik design notes

These design notes explain why fudik keeps its retry sort report sorted, small and free of runtime dependencies.

Scope: retry sort for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.
