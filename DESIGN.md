# qefir design notes

These design notes explain why qefir keeps its html scan report sorted, small and free of runtime dependencies.

Goals: html scan for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- HTML blocks inside Markdown switch the parser into a different mode, so the parser treats that case explicitly.
