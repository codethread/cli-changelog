# CLI Changelog repository

- Preserve the recorded releases in `changelog.json`; `CHANGELOG.md` is generated from that history and must not be edited by hand.
- For setup, review and trust the root `mise.toml`, then run `mise run` (or `mise run bootstrap`) to install locked dependencies with the pinned Bun version and regenerate the changelog.
- For agent workflows, run `bl` from Hub. Use `--cwd` to set the context to this checkout when needed.
