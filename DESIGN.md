# diwid design notes

These design notes explain why diwid keeps its excerpt fix report sorted, small and free of runtime dependencies.

Goals: excerpt fix for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- HTML blocks inside Markdown switch the parser into a different mode, so the parser treats that case explicitly.
