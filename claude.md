# AI Usage Notes

- Keep instructions concise; avoid marketing copy or speculative "key learnings".
- Reflect the real state of this bench (versions above); verify before claiming outcomes.
- Prefer simple, portable commands (no user-specific absolute paths, no unnecessary flags).
- When editing, favor `rg` for search and `bench` commands for framework tasks; avoid manual DB changes.
- Document only what is reproducible on a fresh clone; remove steps that rely on personal environment tweaks.
- Do not convert core apps to git submodules; fetch them with `bench get-app --branch version-15 ...` instead.
- After meaningful work, add concise, non-environment-specific "Key Learnings" to the relevant `.md` files; keep entries short and prune/replace older items to prevent doc bloat.
