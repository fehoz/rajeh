# rajeh design notes

These design notes explain why rajeh keeps its lock wait scan report sorted, small and free of runtime dependencies.

Scope: lock wait scan for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
