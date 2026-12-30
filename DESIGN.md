# gizag design notes

These design notes explain why gizag keeps its mac sort report sorted, small and free of runtime dependencies.

Scope: mac sort for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
