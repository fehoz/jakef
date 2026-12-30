# zecuw design notes

These design notes explain why zecuw keeps its html audit report sorted, small and free of runtime dependencies.

Goals: html audit for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- HTML blocks inside Markdown switch the parser into a different mode, so the parser treats that case explicitly.
