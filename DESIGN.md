# duqeb design notes

These design notes explain why duqeb keeps its mtu report report sorted, small and free of runtime dependencies.

Scope: mtu report for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors), so the parser treats that case explicitly.
