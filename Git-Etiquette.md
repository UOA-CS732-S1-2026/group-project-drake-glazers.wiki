This document outlines the version control conventions our team follows. Sticking to these conventions keeps our history readable, our reviews efficient, and our `main` branch stable.
 
---
 
## Version Control Strategy
 
The team follows **GitHub Flow**. Every issue we work on falls into one of four categories:
 
| Type | Purpose |
|------|---------|
| `build` | Changes that affect the build system or external dependencies |
| `chore` | Maintenance work (dependency bumps, config, tooling) |
| `ci` | Changes to CI configuration files and scripts |
| `docs` | Documentation only changes |
| `feat` | A new feature |
| `fix` | A bug fix |
| `perf` | A code change that improves performance |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `revert` | Reverts a previous commit |
| `style` | Changes that do not affect the meaning of the code (formatting, whitespace, etc.) |
| `test` | Adding missing tests or correcting existing tests |
 
### Workflow
 
For all four categories, the process is the same:
 
1. **Branch off `main`** using the naming convention below.
2. **Commit regularly** following the commit message conventions below.
3. **Open a pull request** with an appropriate title and a short summary of the changes in the description.
4. **Code review** is completed by a team member who was *not* involved in the changes.
5. **Merge into `main`** and delete the branch.
> `main` is always considered deployable. No work happens directly on `main`.
 
---
 
## Naming Conventions
 
### Branch Names
 
```
[type]/[name]
```
 
- **Type** — one of `bug`, `chore`, `feat`, or `improvement`
- **Name** — roughly 4–5 lowercase words, separated by dashes (no spaces, no underscores)
**Examples**
 
```
feat/add-login-with-google
bug/fix-navbar-overflow-mobile
chore/upgrade-react-router-v6
improvement/cache-api-responses
```
 
---
 
### Commit Messages
 
```
[type]([scope]): [message]
```
 
- **Type** — `bug`, `chore`, `feat`, or `improvement`
- **Scope** *(optional)* — the affected part of the app (e.g. `auth`, `navbar`, `api`)
- **Message** — a short, present-tense description of the change
**Examples**
 
```
feat(auth): add Google OAuth sign-in flow
bug(navbar): prevent overflow on small screens
chore: bump eslint to v9
improvement(api): cache GET /users responses
```
 
Commit often, and keep each commit focused on a single logical change. This makes reviews easier and keeps history useful when tracking down bugs later.
 
---
 
### Pull Request Titles
 
```
[type]([scope]): [message] [issue number]
```
 
Same fields as commit messages, with the related issue number appended.
 
**Examples**
 
```
feat(auth): add Google OAuth sign-in flow #42
bug(navbar): prevent overflow on small screens #58
improvement(api): cache GET /users responses #71
```
 
The PR description should include a short summary of the changes so the reviewer has context before reading the diff.
 
---
 
## Quick Reference
 
| Artifact | Format | Example |
|----------|--------|---------|
| Branch | `[type]/[name]` | `feat/add-login-with-google` |
| Commit | `[type]([scope]): [message]` | `feat(auth): add Google OAuth sign-in flow` |
| PR title | `[type]([scope]): [message] [issue number]` | `feat(auth): add Google OAuth sign-in flow #42` |
 
---
 
## Squashing Before Merge
 
Before merging a PR into `main`, **squash your commits** into a single commit. This keeps `main`'s history clean and easy to follow — one commit per merged PR, instead of dozens of "fix typo" / "address review" noise commits.
 
- Use GitHub's **Squash and merge** option when merging the PR.
- The squashed commit message should follow the same `[type]([scope]): [message]` convention as a regular commit.
- The PR's individual commit history is still preserved on the PR itself for reference, but `main` only sees the single tidy commit.
---
 
## Code Review Etiquette
 
A few practical norms that go alongside the conventions above:
 
- The reviewer should **not** be someone who worked on the changes.
- Keep PRs reasonably small — if a branch grows too large, split the work.
- Address review comments with follow-up commits on the same branch rather than force-pushing over history once review has started.
- Once approved, the author (or reviewer) merges the PR and deletes the branch.
 