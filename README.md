# ai.agentskills

Open library of agent skills that gives AI agents the context and capabilities needed to handle complex, multi-step workflows efficiently.

## Skills in this repo

Each skill is a `SKILL.md` you can point your agent at (or copy into your skills directory).

### Documentation


| Skill                 | Path                                                                                 | Summary                                                                                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **changelog-builder** | [documentation/changelog-builder/SKILL.md](documentation/changelog-builder/SKILL.md) | Builds a formatted changelog from git history (ranges, tags, recent commits); groups by conventional-commit types; Keep a Changelog style and semver release notes.       |
| **ticket-writer**     | [documentation/ticket-writer/SKILL.md](documentation/ticket-writer/SKILL.md)         | Turns rough notes into Jira-style work items; same structure works for GitHub Issues, Linear, Azure DevOps, and similar tools (bugs, features, spikes, chores, and more). |


### Git workflows


| Skill                    | Path                                                                                     | Summary                                                                                                                     |
| ------------------------ | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **pr-description**       | [git-contexts/pr-description/SKILL.md](git-contexts/pr-description/SKILL.md)             | Drafts a PR title and markdown description from read-only git (log/diff vs a base branch) for paste into your host’s PR UI. |
| **conventional-commits** | [git-contexts/conventional-commits/SKILL.md](git-contexts/conventional-commits/SKILL.md) | Drafts Conventional Commits 1.0.0 messages (type, scope, body, footers, breaking changes) from diffs or staged changes.     |


