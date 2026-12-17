# wopup design notes

These design notes explain why wopup keeps its symlink map report sorted, small and free of runtime dependencies.

Goal: symlink map for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Reserved names like CON and NUL cannot be files on Windows, so this case is handled explicitly.
