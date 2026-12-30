# mujoz design notes

These design notes explain why mujoz keeps its trim scan report sorted, small and free of runtime dependencies.

Scope: trim scan for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Case folding is not the same as lowercasing for some scripts, so the parser treats that case explicitly.
