---
name: git-daily
description: Use when user says "flow init", "flow commit", "flow sync", "flow status", "feat start", "bugfix start", "rel start", "hotfix start", "feat done", "bugfix done", "rel done", or "hotfix done". Handles the full daily git flow lifecycle with short trigger phrases.
---

# Git Daily Shortcuts

Full git flow lifecycle in short trigger phrases. Execute immediately — no confirmation needed.

> **Note on branch names:** This skill never hard-codes `main`. The production branch is always resolved at runtime via [Resolve the production branch](#resolve-the-production-branch). Anywhere this doc writes `<prod>`, substitute the resolved branch name (`main` **or** `master`).

---

## Resolve the production branch

Run this BEFORE any command that touches the production branch (`flow init`, `hotfix start`, `rel done`, `hotfix done`, push table). It returns the real production branch name into `<prod>`.

```bash
# 1. Source of truth: git-flow config (set by `git flow init`)
git config gitflow.branch.master 2>/dev/null \
  || git config gitflow.branch.main 2>/dev/null \
  || true
```

Resolution order — use the FIRST that succeeds:

1. **git-flow config** above (`gitflow.branch.master`) — authoritative once `flow init` has run.
2. **Existing branch** — `git branch --list master main` (whichever exists; if both exist prefer the one that has the latest tag / is set as `origin/HEAD`):
   ```bash
   git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@'
   ```
3. **Neither exists → ASK the user.** This is the ONLY place in this skill that asks a question. Do not guess.
   > "No production branch found. Create which one as production — `main` or `master`?"

   After the user answers, create it from the current HEAD and continue:
   ```bash
   git branch <prod>            # e.g. git branch master
   ```
   Then run `flow init` (below) using that `<prod>` so git-flow records it permanently.

Report which branch was resolved and how (config / existing / created-after-asking).

## Trigger Reference

| You type | What happens |
|----------|-------------|
| `flow init` | Initialize git flow, push production (`main`/`master`) + `develop` to origin |
| `flow commit` | Stage all → auto conventional commit → push current branch |
| `flow sync` | Pull latest `develop` and rebase current branch on top |
| `flow status` | Show all active feature / bugfix / release / hotfix branches |
| `feat start <name>` | Pull develop → start feature branch → push to origin |
| `bugfix start <name>` | Pull develop → start bugfix branch → push to origin |
| `rel start <version>` | Pull develop → start release branch → push to origin |
| `hotfix start <version>` | Start hotfix off production branch (`main`/`master`) → push to origin |
| `feat done` | Push feature → merge to develop → push develop → delete local |
| `bugfix done` | Push bugfix → merge to develop → push develop → delete local |
| `rel done` | Push release → merge to production (`main`/`master`) + develop → push all + tags → delete local |
| `hotfix done` | Push hotfix → merge to production (`main`/`master`) + develop → push all + tags → delete local |

---

## `flow init` — Initialize Git Flow

Run once on a new repo before any other command.

**Step 1 — Resolve the production branch** via [Resolve the production branch](#resolve-the-production-branch).
- If a production branch already exists (`main` or `master`) → use it, do NOT ask.
- If none exists → **ASK** "Create which one as production — `main` or `master`?", then `git branch <prod>` from current HEAD.

**Step 2 — Initialize git-flow with that branch as production** (non-interactive, so the resolved `<prod>` is honored instead of the tool default):

```bash
git flow init -d                                   # accept defaults for prefixes + develop
git config gitflow.branch.master <prod>            # force production = resolved <prod>
```

Recorded config:
- Production branch: `<prod>` (the one resolved/created above — `main` or `master`)
- Development branch: `develop`
- Prefixes: `feature/`, `release/`, `hotfix/`, `bugfix/`

**Step 3 — Push both base branches:**
```bash
git push --set-upstream origin <prod>
git push --set-upstream origin develop
```

If no remote exists yet: skip push and tell user to run `git remote add origin <url>` first.

Report: which production branch was used and whether it was existing or newly created after asking.

---

## `flow commit` — Quick Commit & Push

Run in parallel: `git status`, `git diff HEAD`, `git branch --show-current`

1. `git add -A`
2. Pick ONE conventional commit prefix:

   | Prefix | When to use |
   |--------|-------------|
   | `feat:` | New feature or new endpoint |
   | `fix:` | Bug fix |
   | `enhance:` | Improvement to existing feature |
   | `refactor:` | Code restructure, no behavior change |
   | `docs:` | Documentation only |
   | `chore:` | Build, config, deps, tooling |
   | `test:` | Adding or fixing tests |
   | `style:` | Formatting, linting |

   **Format (Conventional Commits):**
   ```
   <prefix>(<scope>): <subject>

   <body — WHY this change, not what (optional but preferred)>

   <footer — ticket ref / BREAKING CHANGE (optional)>
   ```

   **Subject line rules** — this is what people read in `git log --oneline`:
   - `<scope>` = the module/area touched (`lfx`, `fx`, `cbs`, `auth`, `deploy`…). Derive it from the changed file paths. Include it whenever the change is local to one area — it's what makes a commit instantly recognizable.
   - Imperative mood ("add", "fix", "remove" — not "added", "fixes")
   - ≤ 50 chars, start lowercase, **no period at the end**
   - Describe the OUTCOME, not the file (`fix(cbs): add serviceRef to reversal request`, not `fix: update model`)

   **Body** — add 1–3 lines when the *why* isn't obvious from the subject. Wrap ~72 chars. Skip for trivial changes (`style`, `docs`, simple `chore`).

   **One logical change per commit.** If `git diff` spans unrelated areas, don't lump them — commit separately so each line in the log is one understandable thing.

   - ✅ Good (scope + clear outcome):
     - `feat(lfx): add portal user fields to login & FX transfer`
     - `fix(cbs): add serviceRef to reversal request model`
     - `chore(deploy): bump deploy.sh for prod-1.0.5 release`
   - ✅ Good (with body for the *why*):
     ```
     feat(auth): add OTP retry limit for mobile login

     Repeated OTP requests let attackers brute-force codes.
     Cap at 5 attempts / 10 min, then lock the session.

     Refs: JIRA-1234
     ```
   - ❌ Bad: `updated files`, `changes`, `wip`, `fix: update model` (which model? why?)

3. Commit (heredoc preserves the multi-line body):
   ```bash
   git commit -m "$(cat <<'EOF'
   <prefix>(<scope>): your generated subject here

   Optional body explaining WHY.
   EOF
   )"
   ```
   For a one-line commit (no body needed), a simple `git commit -m "<prefix>(<scope>): subject"` is fine.
4. Push: `git push origin <current-branch>`
   - No upstream yet? Use: `git push --set-upstream origin <branch>`

5. Report: branch name, commit message used, push result.

If nothing to commit: say so and stop.

---

## `flow sync` — Sync Branch with Latest Develop

Use when your feature or bugfix branch is behind develop. Keeps your branch up to date and avoids large merge conflicts at finish time.

1. Fetch latest from remote:
   ```bash
   git fetch origin
   ```
2. Rebase current branch onto latest develop:
   ```bash
   git rebase origin/develop
   ```
3. Push the rebased branch:
   ```bash
   git push --force-with-lease origin <current-branch>
   ```
   (`--force-with-lease` is safe — it refuses to push if someone else has pushed to the same branch)

4. Report: how many commits were rebased, current branch name.

If rebase conflict: stop, list conflicting files, ask user to resolve then run `git rebase --continue`.

> Only use on `feature/*` or `bugfix/*` branches — never rebase `develop`, the production branch (`main`/`master`), `release/*`, or `hotfix/*`.

---

## `flow status` — View All Active Branches

Shows everything currently in flight at a glance.

```bash
echo "▶ Current branch:" && git branch --show-current
echo "" 
echo "▶ Features:"   && git flow feature list  2>/dev/null || echo "  none"
echo "▶ Bugfixes:"   && git flow bugfix list   2>/dev/null || echo "  none"
echo "▶ Releases:"   && git flow release list  2>/dev/null || echo "  none"
echo "▶ Hotfixes:"   && git flow hotfix list   2>/dev/null || echo "  none"
echo ""
echo "▶ Recent commits (current branch):"
git log --oneline -5
```

Report: display the output cleanly — current branch, all active branches by type, last 5 commits.

---

## `feat start <name>` — Start Feature Branch

Always pull develop first to branch from the latest code.

```bash
git pull origin develop
git flow feature start <name>
git push --set-upstream origin feature/<name>
```

Report: branched from latest develop, `feature/<name>` pushed to origin.

---

## `bugfix start <name>` — Start Bugfix Branch

For bug fixes on `develop` that don't need a full feature branch.

```bash
git pull origin develop
git flow bugfix start <name>
git push --set-upstream origin bugfix/<name>
```

Report: branched from latest develop, `bugfix/<name>` pushed to origin.

---

## `rel start <version>` — Start Release Branch

```bash
git pull origin develop
git flow release start <version>
git push --set-upstream origin release/<version>
```

Report: branched from latest develop, `release/<version>` pushed to origin.

---

## `hotfix start <version>` — Start Hotfix Branch

Hotfix always branches off the production branch — for urgent production fixes only.
First [Resolve the production branch](#resolve-the-production-branch) to get `<prod>`.

```bash
git pull origin <prod>
git flow hotfix start <version>
git push --set-upstream origin hotfix/<version>
```

Report: branched from latest `<prod>`, `hotfix/<version>` pushed to origin.

---

## `feat done` — Finish Feature Branch

Exact order — do not skip steps:

1. **Commit pending changes** — if `git status` shows changes, run `flow commit` first
2. **Push feature branch:**
   ```bash
   git push origin feature/<name>
   ```
3. **Finish feature** (merges to develop, deletes local):
   ```bash
   git flow feature finish <name>
   ```
4. **Push develop:**
   ```bash
   git push origin develop
   ```
5. Report: feature pushed → merged into develop → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## `bugfix done` — Finish Bugfix Branch

Exact order — do not skip steps:

1. **Commit pending changes** — if `git status` shows changes, run `flow commit` first
2. **Push bugfix branch:**
   ```bash
   git push origin bugfix/<name>
   ```
3. **Finish bugfix** (merges to develop, deletes local):
   ```bash
   git flow bugfix finish <name>
   ```
4. **Push develop:**
   ```bash
   git push origin develop
   ```
5. Report: bugfix pushed → merged into develop → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## Push after release / hotfix finish

Used by `rel done` and `hotfix done` step 4. First [Resolve the production branch](#resolve-the-production-branch) to get `<prod>`. **Run each push as a separate command — never chain with `&&`.**

If the `<prod>` push fails (protected branch), `develop` and tags must still be pushed.

```bash
git push origin develop
git push origin <prod>
git push origin <version>
git push --tags
```

| Push | Required? | On failure |
|------|-----------|------------|
| `develop` | Yes | Stop and report |
| `<prod>` (`main`/`master`) | Yes | Continue — warn user (often protected on GitLab) |
| `origin <version>` | **Yes — always** | Stop and report — tag is the deploy artifact |
| `--tags` | Yes | Warn if fails; `<version>` push above is the critical one |

Report a result table for all four pushes. If `<prod>` failed but tag succeeded, say clearly:
- local merge to `<prod>` is done
- `origin/<prod>` still needs Maintainer MR or manual push
- tag `<version>` is on origin and safe to deploy from

### macOS `git flow finish` tag message

macOS `getopt` rejects spaces in `-m "Release v118"`. Use no-space message + non-interactive editor:

```bash
GIT_EDITOR=true git flow release finish -mRelease <version>
GIT_EDITOR=true git flow hotfix finish -mHotfix <version>
```

---

## `rel done` — Finish Release Branch

Exact order — do not skip steps:

1. **Commit pending changes** — if `git status` shows changes, run `flow commit` first
2. **Push release branch:**
   ```bash
   git push origin release/<version>
   ```
3. **Finish release** (merges to production `<prod>` + develop, creates annotated tag, deletes local):
   ```bash
   GIT_EDITOR=true git flow release finish -mRelease <version>
   ```
4. **Push to origin** — follow [Push after release / hotfix finish](#push-after-release--hotfix-finish) (four separate commands)
5. Report: release merged locally → develop/`<prod>`/tag push results → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## `hotfix done` — Finish Hotfix Branch

Exact order — do not skip steps:

1. **Commit pending changes** — if `git status` shows changes, run `flow commit` first
2. **Push hotfix branch:**
   ```bash
   git push origin hotfix/<version>
   ```
3. **Finish hotfix** (merges to production `<prod>` + develop, creates annotated tag, deletes local):
   ```bash
   GIT_EDITOR=true git flow hotfix finish -mHotfix <version>
   ```
4. **Push to origin** — follow [Push after release / hotfix finish](#push-after-release--hotfix-finish) (four separate commands)
5. Report: hotfix merged locally → develop/`<prod>`/tag push results → local branch deleted.

If merge conflict: stop, list conflicting files, ask user to resolve.

---

## Rules

- Execute immediately — never ask for confirmation. **The only exception:** when NO production branch exists yet, ask "create `main` or `master`?" (see [Resolve the production branch](#resolve-the-production-branch)) before initializing.
- Never hard-code `main` — always resolve the production branch first; substitute `<prod>` with the resolved name (`main`/`master`)
- Never force-push (exception: `flow sync` uses `--force-with-lease` which is safe)
- Never delete a branch after a merge conflict
- Always push the branch to origin BEFORE running `git flow finish`
- Always pull the base branch BEFORE running `git flow start`
- Always pass `-m` to `git flow finish` on release/hotfix (no spaces on macOS: `-mRelease` / `-mHotfix`)
- **Always push tags to origin after release/hotfix finish** — run `git push origin <version>` as its own command; never skip tags because the `<prod>` push failed
- Never chain develop/`<prod>`/tags pushes with `&&` on release/hotfix finish
