# qidun design notes

These design notes explain why qidun keeps its bogon lint report sorted, small and free of runtime dependencies.

Goals: bogon lint for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Zone identifiers such as %eth0 are part of link-local IPv6 text, so the parser treats that case explicitly.
