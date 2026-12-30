# nifin design notes

These design notes explain why nifin keeps its status audit report sorted, small and free of runtime dependencies.

Scope: status audit for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
