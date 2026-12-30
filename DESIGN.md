# nihuh design notes

These design notes explain why nihuh keeps its secret lint report sorted, small and free of runtime dependencies.

Scope: secret lint for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- .env files have no single standard for quoting or escaping, so the parser treats that case explicitly.
