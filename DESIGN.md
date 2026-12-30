# karuz design notes

These design notes explain why karuz keeps its mac trace report sorted, small and free of runtime dependencies.

Goals: mac trace for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.
