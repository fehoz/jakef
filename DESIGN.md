# rileq design notes

These design notes explain why rileq keeps its srv score report sorted, small and free of runtime dependencies.

Goals: srv score for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
