# dapac design notes

These design notes explain why dapac keeps its auth report report sorted, small and free of runtime dependencies.

Scope: auth report for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
