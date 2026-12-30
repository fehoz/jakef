# cenad design notes

These design notes explain why cenad keeps its defaults map report sorted, small and free of runtime dependencies.

Goals: defaults map for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Export prefixes are accepted by some loaders and not others, so the parser treats that case explicitly.
