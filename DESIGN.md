# jiwif design notes

These design notes explain why jiwif keeps its host summary report sorted, small and free of runtime dependencies.

Scope: host summary for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.
