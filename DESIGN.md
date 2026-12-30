# wipal design notes

These design notes explain why wipal keeps its link guard report sorted, small and free of runtime dependencies.

Scope: link guard for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.
