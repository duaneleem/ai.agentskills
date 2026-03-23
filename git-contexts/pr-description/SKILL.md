---
name: pr-description
description: Drafts a pull request title plus description markdown for copy-paste into a manually created PR, using read-only git (log/diff) against a base branch. Use when writing PR text before opening a PR in the hosting UI, or when the user wants a PR title and body from branch commits or diff without automating git writes or PR creation.
---

# Pull request description

## When to apply

Use this skill when the user wants a PR description derived from **actual repository state**, not from guesswork. Prefer **git output** over memory.

## Constraints

- **Deliverable**: Always return a **PR title** (plain text, one line, for the title field) **and** **markdown for the description field**, using the format in [Output template](#output-template). Both are required every time.
- **Read-only git**: Use only commands that **inspect** history and diffs (`git log`, `git diff`, `git merge-base`, `git show`, `git diff --stat`, etc.). Do **not** run `git commit`, `git push`, `git merge`, rebase, reset, checkout that changes branches/files, or any other command that **modifies** the repo unless the user explicitly asks.
- **No PR automation**: Do **not** create or update pull requests via CLI, API, or hosting tools unless the user explicitly asks.

## Gather context (run as needed)

1. **Commits on the branch** (adjust `main` to the user’s base if different):

   ```bash
   git log main..HEAD --oneline
   git log main..HEAD --no-walk --format=%B  # or full messages per commit as needed
   ```

2. **Diff against the merge base** (captures what the PR actually changes relative to base):

   ```bash
   git merge-base HEAD main
   git diff "$(git merge-base HEAD main)"...HEAD
   ```

   For a quick size check first: `git diff --stat "$(git merge-base HEAD main)"...HEAD`

3. **If the user named a different base** (e.g. `develop`, `origin/main`): substitute that ref for `main` in the commands above.

4. **User-supplied title or ticket**: If the user gave an exact title, use it (or minimally adjust for clarity). Otherwise derive the title from commits + diff. Put ticket URLs in a **Links** section inside the description when relevant.

## How to draft

1. **Infer intent** from commits first, then **validate and refine** against the diff (files touched, behavior change vs. refactor vs. docs-only).
2. **Group changes** logically (by feature, subsystem, or concern), not necessarily one bullet per commit.
3. **Call out** breaking changes, migrations, config/env updates, and anything that needs **manual verification**.
4. If commits follow Conventional Commits, mirror that vocabulary in headings or bullets for consistency; for full commit-message rules, see [../conventional-commits/SKILL.md](../conventional-commits/SKILL.md).
5. **PR title**: Encode the **same primary intent** as the summary in one plain-text line (not a duplicate paragraph—just the headline).

## Output template

Use this structure unless the user or project specifies another. The user copies the **title** into the host’s title field and everything under the separator into the **description** field.

```markdown
PR title:
[Single plain-text line. Imperative, specific; ~50–72 characters when practical. If the repo uses Conventional Commits for PR titles, use `type(scope): description` when it fits.]

---

## Summary

[1–3 sentences: what this PR does and why.]

## Changes

- [User-visible or architectural change]
- [Another grouped change]

## How to test

- [Concrete step or command]
- [Expected outcome]

## Notes / risks (optional)

- [Rollout, backwards compatibility, follow-ups, known limitations]
```

**Guidelines**

- **Title**: No markdown headings (`#`) in the title line; hosts expect plain text. One line only.
- Lead with **what reviewers need to know** in the body; avoid repeating the entire diff.
- Use **complete sentences**; keep bullets scannable.
- Omit empty sections rather than writing “N/A” unless the template is fixed by policy.
- If the diff is large, add a **high-level** “Changes” section and optionally **file areas** (e.g. “mostly `src/auth/` and `docs/`”).

## Checklist before returning

- [ ] **PR title** (one plain line) **and** description markdown are both present and **copy-paste-ready**; no repo or remote changes were made unless the user asked
- [ ] Based on **merge-base diff** and **commit range**, not on unstated assumptions
- [ ] Summary matches the **primary** intent of the branch
- [ ] Testing section is **actionable** where behavior changed
- [ ] Breaking changes or operational impact called out if present
