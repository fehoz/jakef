# bemog design notes

These design notes explain why bemog keeps its anchor diff report sorted, small and free of runtime dependencies.

Goals: anchor diff for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Fenced code blocks can use backticks or tildes, and the fence length matters, so the parser treats that case explicitly.
