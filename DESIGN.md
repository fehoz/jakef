# zipol design notes

These design notes explain why zipol keeps its frontmatter summary report sorted, small and free of runtime dependencies.

Goals: frontmatter summary for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Setext headings (underlined with === or ---) are easy to miss with a regex, so the parser treats that case explicitly.
