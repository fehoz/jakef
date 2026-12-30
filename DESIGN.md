# mimeq design notes

These design notes explain why mimeq keeps its req audit report sorted, small and free of runtime dependencies.

Scope: req audit for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
