# vumeg design notes

These design notes explain why vumeg keeps its gzip audit report sorted, small and free of runtime dependencies.

Scope: gzip audit for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A 304 response carries no body, so validators matter, so the parser treats that case explicitly.
