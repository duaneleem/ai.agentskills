---
name: conventional-commits
description: Drafts commit messages that follow Conventional Commits 1.0.0 (type, optional scope, description, body, footers, breaking changes). Use when writing commit messages, summarizing git diffs or staged changes, or when the user asks for conventional commits, semantic commits, or changelog-friendly messages.
---

# Conventional Commits

Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). The first line MUST match:

```
<type>[optional scope][optional !]: <description>
```

- **type**: noun describing intent (`feat`, `fix`, or another allowed type; see below).
- **scope**: optional; noun in parentheses describing the area, e.g. `fix(parser):`.
- **!**: optional; present immediately before `:` when the change is breaking (see Breaking changes).
- **description**: short summary immediately after `: ` (required). Use imperative mood and no trailing period unless the team’s style requires it.

Optional **body**: one blank line after the description; free-form paragraphs explaining context.

Optional **footers**: one blank line after the body; each footer is a token, then `:<space>` or `<space>#`, then value. Footer tokens use hyphens instead of spaces (except the special `BREAKING CHANGE` token). `BREAKING-CHANGE` in a footer is synonymous with `BREAKING CHANGE`.

## Types

- **`feat`**: new user-facing capability (maps to SemVer **MINOR** when releasing).
- **`fix`**: bug fix (maps to **PATCH**).
- **Other types** are allowed; common ones from tooling such as Angular/commitlint include: `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`. Pick the type that best matches the primary change; if several apply, prefer **multiple commits** when practical.

## Breaking changes

Indicate breaking changes **either**:

- Add `!` before the colon: `feat(api)!: remove legacy upload endpoint`, or
- Add a footer: `BREAKING CHANGE: <description>` (token MUST be uppercase `BREAKING CHANGE`).

Breaking changes map to SemVer **MAJOR** regardless of type.

## How to generate a message from changes

1. Inspect `git diff` / staged files (or the user’s summary) and identify the **single primary intent** (feature, fix, docs-only, etc.).
2. Choose **type** and optional **scope** (module, package, or area of the codebase).
3. Write **description** as a concise imperative phrase (e.g. “add…”, “fix…”, “remove…”).
4. Add a **body** when the “why” or non-obvious details matter for reviewers or changelog readers.
5. Add **footers** for references (`Refs: #123`), reviewers, co-authors, or `BREAKING CHANGE:` when applicable.
6. If the change mixes unrelated concerns, split into separate commits with separate messages when possible.

## Examples

**Feature with scope**

```
feat(lang): add Polish language
```

**Fix with body**

```
fix: prevent racing of requests

Introduce a request id and dismiss responses other than from the latest request.
```

**Breaking change with `!`**

```
feat!: send an email when a product is shipped
```

**Breaking change with scope and footer**

```
feat(api)!: replace token response shape

BREAKING CHANGE: access_token is now nested under data.auth
```

**Docs only**

```
docs: correct spelling of CHANGELOG
```

**Suggested revert shape** (when reverting; tooling may vary)

```
revert: let us never again speak of the noodle incident

Refs: 676104e, a215868
```

## Checklist before finalizing

- [ ] First line is `<type>(<scope>)?: <description>` or `<type>(<scope>)?!: <description>` for breaking via `!`
- [ ] Description is specific enough to scan in `git log --oneline`
- [ ] Body/footers separated from description by a blank line
- [ ] Any breaking change uses `!` and/or `BREAKING CHANGE:` footer per spec
