---
name: changelog-builder
description: Compiles repository changes into a formatted changelog from git commit history (ranges, tags, or recent commits). Groups entries by type when conventional commits are present, maps to Keep a Changelog–style sections, and supports semver release notes. Use when the user wants a changelog, release notes, “what changed since…”, or a formatted summary from git log.
---

# Changelog builder

## When to apply

Use when the user wants a **changelog**, **release notes**, or a **human-readable summary of commits** derived from **git history**—not when they only want raw `git log` output unless they ask for that explicitly.

## Constraints

- **Source of truth**: Derive entries from **actual git history** (`git log`, tags, merges). Do not invent changes, versions, or dates.
- **If git is unavailable** or the path is wrong: say so and ask for repo path or offer to draft from **user-supplied commit messages** only, labeled as unverified.
- **No fabrication**: If author, issue link, or PR number is unknown, omit it rather than guess.

## Gather context

Infer when possible; ask only if blocking.

1. **Scope**: Since tag `v1.2.0`? Between two refs? Last N commits? Since date? Entire history (usually no—confirm).
2. **Version label**: Next release version (e.g. `1.3.0`) or “Unreleased”.
3. **Format**: Default [Keep a Changelog](https://keepachangelog.com/) shape unless the user names another (GitHub Releases, plain bullets, product-facing vs technical).
4. **Conventional commits**: If messages follow `type(scope): subject`, group and label by type; otherwise group by **themes** (infer from subjects) or list chronologically with light grouping.
5. **Audience**: Engineers (technical), release comms (higher level), or both (summary + details).

## How to build

1. **Resolve the range** using the user’s scope. Typical commands (run from repo root):

   ```bash
   git log <rev-range> --no-merges --pretty=format:"%h %s"   # summary
   git log <rev-range> --no-merges --pretty=format:"%h|%ad|%an|%s" --date=short   # with date/author
   ```

   Use `--first-parent` when the user wants **only mainline** history (fewer merge noise). Include merges if they carry the real change message.

2. **Normalize entries**: One logical change per bullet where possible; squash noisy “fix typo” chains if the user asked for a **readable** changelog (note the collapse in a footnote only if needed).

3. **Map to sections** (Keep a Changelog default):

   | Conventional type / signal | Section |
   |----------------------------|---------|
   | `feat`, new capability | Added |
   | `fix`, `perf`, bug-like | Fixed |
   | `BREAKING CHANGE`, `!` in type, major bump | **Breaking** under Changed, or top “Breaking changes” block |
   | `security` | Security |
   | `deprecate` | Deprecated |
   | `remove`, deleted API | Removed |
   | `docs`, `chore`, `ci`, `refactor` (no user-visible behavior) | Often omit or fold under Changed / internal note—match user preference |

4. **Ordering**: Newest release first. Within a version, **groups** (Added → Changed → Deprecated → Removed → Fixed → Security) then bullets (newest-first or oldest-first—pick one and stay consistent; default **newest-first** for scanability).

5. **Links**: If the remote is known, optional footnote style: ``[`abc1234`](https://…/commit/abc1234)``—only when URL is provided or user asks.

## Output template (default)

Use semantic version headings. Date = **release date** if known; else `YYYY-MM-DD` from tag or `TBD`.

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Breaking changes
- …

### Added
- …

### Changed
- …

### Deprecated
- …

### Removed
- …

### Fixed
- …

### Security
- …
```

For **Unreleased**, use `## [Unreleased]` and same subsections as needed.

## Short variant (GitHub Release notes)

When the user wants a **compact** release blurb:

- One short **Summary** paragraph (themes only).
- **Highlights** (3–7 bullets).
- Optional **Full list** collapsed or as secondary section.

## Checklist before returning

- [ ] Entries reflect **verified** git history for the requested range
- [ ] Version and date are correct or explicitly `TBD` / `Unreleased`
- [ ] Breaking changes are called out if present in commits
- [ ] Internal-only churn is de-emphasized or separated unless the user wants exhaustive detail
- [ ] Format matches default or the user’s named format

## Additional resources

For strict Keep a Changelog rules and rationale, see [reference.md](reference.md).
