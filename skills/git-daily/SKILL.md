---
name: git-daily
description: Use when user says "flow init", "flow commit", "feat start", "rel start", "hotfix start", "feat done", "rel done", or "hotfix done". Handles all daily git flow shortcuts: initialize git flow, quick commit+push, start/finish feature, release, and hotfix branches.
---

# Git Daily Shortcuts

One skill for all daily git flow shortcuts. Execute immediately — no confirmation needed.

## Trigger Reference

| User types | Action |
|-----------|--------|
| `flow init` | Initialize git flow on current repo and push branches to origin |
| `flow commit` | Stage all → auto conventional commit → push current branch |
| `feat start <name>` | Start new feature branch and push to origin |
| `rel start <version>` | Start new release branch and push to origin |
| `hotfix start <version>` | Start new hotfix branch off main and push to origin |
| `feat done` | Push feature branch → merge to develop → push develop → delete local |
| `rel done` | Push release branch → finish release → push all + tags → delete local |
| `hotfix done` | Push hotfix branch → finish hotfix → push all + tags → delete local |

---

## `flow init` — Initialize Git Flow

Run this once on a new repo before using any other commands.

```bash
git flow init -d
```

The `-d` flag accepts all defaults:
- Production branch: `main` (or `master`)
- Development branch: `develop`
- Feature prefix: `feature/`
- Release prefix: `release/`
- Hotfix prefix: `hotfix/`
- Tag prefix: (empty)

Then push both base branches:
```bash
git push --set-upstream origin main
git push --set-upstream origin develop
```

Report: git flow initialized, main and develop pushed to origin.

If repo has no remote yet: skip the push step and tell the user to add a remote first with `git remote add origin <url>`.

---

## `flow commit` — Quick Commit & Push

Run in parallel: `git status`, `git diff HEAD`, `git branch --show-current`

1. `git add -A`
2. Generate commit message — pick ONE prefix:

   | Prefix | When |
   |--------|------|
   | `feat:` | new feature or endpoint |
   | `fix:` | bug fix |
   | `enhance:` | improvement to existing feature |
   | `refactor:` | restructure, no behavior change |
   | `docs:` | documentation only |
   | `chore:` | build, config, deps, tooling |
   | `test:` | adding or fixing tests |
   | `style:` | formatting, linting |

   Format: `<prefix> <short summary, imperative mood>`
   - Good: `feat: add OTP retry limit for mobile login`
   - Bad: `updated files`, `changes`, `wip`

3. Commit:
   ```bash
   git commit -m "$(cat <<'EOF'
   feat: your generated message here
   EOF
   )"
   ```
4. `git push origin <current-branch>` (if no upstream: `git push --set-upstream origin <branch>`)
5. Report: branch, commit message, push result.

If nothing to commit: say so and stop.

---

## `feat start <name>` — Start Feature Branch

```bash
git flow feature start <name>
git push --set-upstream origin feature/<name>
```

Report: branch `feature/<name>` created and pushed to origin.

---

## `rel start <version>` — Start Release Branch

```bash
git flow release start <version>
git push --set-upstream origin release/<version>
```

Report: branch `release/<version>` created and pushed to origin.

---

## `hotfix start <version>` — Start Hotfix Branch

Hotfix branches off `main` for urgent production fixes.

```bash
git flow hotfix start <version>
git push --set-upstream origin hotfix/<version>
```

Report: branch `hotfix/<version>` created from main and pushed to origin.

---

## `feat done` — Finish Feature Branch

Order matters — follow exactly:

1. **Commit pending** — if `git status` shows changes, run `flow commit` first
2. **Push feature branch to origin:**
   ```bash
   git push origin feature/<name>
   ```
3. **Finish feature** (merges to develop, deletes local branch):
   ```bash
   git flow feature finish <name>
   ```
4. **Push develop:**
   ```bash
   git push origin develop
   ```
5. Report: feature branch pushed → merged into develop → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## `rel done` — Finish Release Branch

Order matters — follow exactly:

1. **Commit pending** — if `git status` shows changes, run `flow commit` first
2. **Push release branch to origin:**
   ```bash
   git push origin release/<version>
   ```
3. **Finish release** (merges to main + develop, creates tag, deletes local branch):
   ```bash
   git flow release finish <version>
   ```
   Use `<version>` as the tag message when prompted.
4. **Push everything:**
   ```bash
   git push origin develop && git push origin main && git push --tags
   ```
5. Report: release pushed → merged into main + develop → tags pushed → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## `hotfix done` — Finish Hotfix Branch

Order matters — follow exactly:

1. **Commit pending** — if `git status` shows changes, run `flow commit` first
2. **Push hotfix branch to origin:**
   ```bash
   git push origin hotfix/<version>
   ```
3. **Finish hotfix** (merges to main + develop, creates tag, deletes local branch):
   ```bash
   git flow hotfix finish <version>
   ```
   Use `<version>` as the tag message when prompted.
4. **Push everything:**
   ```bash
   git push origin develop && git push origin main && git push --tags
   ```
5. Report: hotfix pushed → merged into main + develop → tags pushed → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## Rules

- Never ask for confirmation — execute and report
- Never force-push
- Never delete branch if there was a merge conflict
- Always push the branch to origin BEFORE running `git flow finish`
