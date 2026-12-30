# dasag design notes

These design notes explain why dasag keeps its cookie sort report sorted, small and free of runtime dependencies.

Scope: cookie sort for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
