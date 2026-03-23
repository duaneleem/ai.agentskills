# Changelog builder — reference

## Keep a Changelog (summary)

- Versions are **sorted descending** (newest at top).
- Each version has a **date**; unreleased work lives under `[Unreleased]`.
- Categories are **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**, **Security**—omit empty sections.
- See [Keep a Changelog](https://keepachangelog.com/) for full guidance.

## Git revision ranges (examples)

| Intent | Example |
|--------|---------|
| Since last tag | `v1.2.0..HEAD` (after verifying tag exists) |
| Between releases | `v1.1.0..v1.2.0` |
| Last 50 commits | `HEAD~50..HEAD` |

Always confirm tags with `git tag -l` or `git describe` when the user names a version.

## Conventional Commits (quick map)

- `feat:` → Added (user-facing) or Changed if behavior change without “new feature” framing.
- `fix:` → Fixed.
- `perf:` → Fixed or Changed (note performance).
- `docs:`, `test:`, `chore:`, `ci:` → Often skip public changelog or single “Maintenance” line unless the user wants exhaustive lists.
- Footer `BREAKING CHANGE:` or `type!:` → Breaking changes section.
