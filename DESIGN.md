# gojof design notes

These design notes explain why gojof keeps its port sort report sorted, small and free of runtime dependencies.

Scope: port sort for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line values need quotes and are often mishandled, so the parser treats that case explicitly.
