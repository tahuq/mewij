# mewij design notes

These design notes explain why mewij keeps its type stats report sorted, small and free of runtime dependencies.

Goal: type stats for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Type and subtype are case-insensitive, parameter values may not be, so this case is handled explicitly.
