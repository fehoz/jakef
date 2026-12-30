# gubah design notes

These design notes explain why gubah keeps its code score report sorted, small and free of runtime dependencies.

Scope: code score for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Heading anchors differ between renderers when titles contain punctuation or emoji, so the parser treats that case explicitly.
