# cafod design notes

These design notes explain why cafod keeps its frontmatter audit report sorted, small and free of runtime dependencies.

Goals: frontmatter audit for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.
