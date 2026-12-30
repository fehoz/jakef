# gesih design notes

These design notes explain why gesih keeps its req count report sorted, small and free of runtime dependencies.

Scope: req count for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line values need quotes and are often mishandled, so the parser treats that case explicitly.
