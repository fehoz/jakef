# jivoq design notes

These design notes explain why jivoq keeps its ipv4 score report sorted, small and free of runtime dependencies.

Goals: ipv4 score for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.
