---
name: ticket-writer
description: Structures rough input into Jira-ready work items by default, with the same sections portable to GitHub Issues, Linear, Azure DevOps, or any tool with a title plus description. Covers bugs, features, spikes, chores, tech debt, docs, process changes, and other tickets—not only defects. Use when the user wants a Jira ticket, issue, story, task, epic, or clear requirements from informal notes.
---

# Ticket writer

## When to apply

Use when the user has **informal input** (chat, bullets, “we should…”, meeting notes) and needs a **single work item** that triage, engineering, or stakeholders can execute or prioritize.

Work item types include **anything** that belongs on a board or in a backlog: new capabilities, improvements, bugs, refactors, spikes, operational tasks, documentation, compliance, design asks, and epics (high-level).

## Default: Jira, portable everywhere

- **Primary shape**: Use the [Jira description template](#jira-description-template) unless the user names another system. The same headings and bullets paste cleanly into **GitHub / Linear / ADO / other** issue bodies—only the title field and metadata (issue type, labels, components) change per tool.
- If the user names a **non-Jira** tool **and** wants that host’s idioms (e.g. GitHub’s first comment as full spec), use [Alternate: GitHub-style body](#alternate-github-style-body) or mirror their requested structure.
- If **no tool** is named, still use the **Jira template** and add one line: *Same structure maps to any system’s description field.*

## Constraints

- **Deliverable**: **Copy-paste-ready** title plus description. Honor project keys, components, labels, or custom fields only when the user supplies them.
- **No fabrication**: Unknowns → `TBD`, `Assumption: …`, or **Open questions**. Do not invent URLs, ticket IDs, versions, or quotes.
- **One ticket, one main outcome**. Split unrelated work into **Related / follow-up tickets** or ask what to prioritize first.

## Gather context

Infer when possible; ask only if blocking.

1. **Kind of work**: Feature, bug, spike, chore, epic, etc. (user or team taxonomy).
2. **Who cares**: Dev, QA, PM, support, compliance—sets depth and tone.
3. **Impact / urgency**: If stated (customers, revenue, deadlines, risk).
4. **Tool hints**: Jira project, plain markdown vs wiki in Jira, required sections from team policy.

## How to draft

1. **Title**: Outcome- or change-specific; scannable in a backlog (~60–80 characters when practical). Avoid generic titles (“Update API”, “Fix bug”).
2. **Summary**: What this ticket is **about** and **why it matters**—whether it is a fix, a new behavior, research, or cleanup.
3. **Body sections**—include what applies; **omit** irrelevant blocks (do not leave empty “N/A” sections unless the team requires a fixed template):

   | Situation | Emphasize |
   |-----------|-----------|
   | **Bug / defect** | Steps to reproduce, expected vs actual, environment, frequency |
   | **Feature / improvement** | Goal, user value, scope (in/out), constraints, success signals |
   | **Spike / investigation** | Question to answer, time box, definition of done (e.g. doc, POC, recommendation) |
   | **Chore / tech debt** | Current pain, intended end state, how we know it is done |
   | **Epic / large initiative** | Outcomes, boundaries, suggested child work (high level only) |

4. **Acceptance criteria**: Testable bullets (Given/When/Then is fine). Prefer **observable outcomes** unless the user asked for a specific implementation.
5. **Technical notes** (optional): Suspected area, APIs, flags—label hypotheses as such.
6. **Links**: Only if the user provided them (mocks, docs, related work).

## Jira description template

Use **wiki-style** headings (`h2.`) when the team uses Jira wiki markup; use **`##` markdown headings** when the description field is markdown. Same content either way.

Include **only** sections that fit the ticket; for a greenfield feature, skip repro/actual/expected.

```markdown
h2. Summary
[One paragraph: what this work item is and why we are doing it]

h2. Context / background
[Optional: how we got here, related decisions]

h2. Goals / outcomes
[What “done” means from a product or user perspective—not only for features]

h2. Scope
* In scope: …
* Out of scope: …

h2. User story (optional)
As a …, I want …, so that …

h2. Steps to reproduce (defects only)
1. …
2. …

h2. Expected result (defects or contractual behavior)
…

h2. Actual result (defects)
…

h2. Acceptance criteria
* [ ] …
* [ ] …

h2. Technical notes (optional)
…

h2. Dependencies / risks (optional)
…

h2. Open questions
* …
```

## Alternate: GitHub-style body

Use when the user explicitly wants a GitHub Issue-shaped body. Content should still match the work item type (feature vs bug, etc.).

```markdown
## Summary
…

## Context
…

## Goals (or Problem statement for defects)
…

## Proposed direction / approach (optional)
…

## Acceptance criteria
- [ ] …

## Additional context
…
```

**Title** for the issue title field: prefix with `Title:` on its own line when it helps copy-paste.

## Generic (minimal labels)

For tools that only need labeled paragraphs:

```markdown
**Title:** …

**Type:** …

**Priority:** … (or TBD)

**Description:**
…

**Acceptance criteria:**
- …

**Open questions:**
- …
```

## Checklist before returning

- [ ] Title and description stand alone; work type (feature, bug, etc.) is clear without reading the chat
- [ ] Sections match the kind of work (no empty defect blocks on pure feature tickets unless required)
- [ ] Default is Jira-shaped body unless another format was requested; universality is preserved
- [ ] Acceptance criteria are testable; assumptions and unknowns are visible
- [ ] No invented facts; links and IDs only when provided
