# wubuz design notes

These design notes explain why wubuz keeps its excerpt lint report sorted, small and free of runtime dependencies.

Scope: excerpt lint for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Fenced code blocks can use backticks or tildes, and the fence length matters, so the parser treats that case explicitly.
