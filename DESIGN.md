# qemef design notes

These design notes explain why qemef keeps its secret fix report sorted, small and free of runtime dependencies.

Scope: secret fix for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
