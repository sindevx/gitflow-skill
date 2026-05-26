# git-flow-skills

A Claude Code skill that gives you short trigger phrases for your entire daily git flow workflow — no more typing long git commands.

## What It Does

Type a short phrase in Claude Code and it handles the full git flow operation for you.

| You type | What happens |
|----------|-------------|
| `flow init` | Initialize git flow, push `main` + `develop` to origin |
| `flow commit` | Stage all → auto conventional commit → push current branch |
| `flow sync` | Pull latest develop and rebase current branch on top |
| `flow status` | List all active feature / bugfix / release / hotfix branches |
| `feat start <name>` | Pull develop → start feature branch → push to origin |
| `bugfix start <name>` | Pull develop → start bugfix branch → push to origin |
| `rel start <version>` | Pull develop → start release branch → push to origin |
| `hotfix start <version>` | Pull main → start hotfix branch → push to origin |
| `feat done` | Push feature → merge to develop → push develop → delete local |
| `bugfix done` | Push bugfix → merge to develop → push develop → delete local |
| `rel done` | Push release → merge to main + develop → push all + tags → delete local |
| `hotfix done` | Push hotfix → merge to main + develop → push all + tags → delete local |

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- [git-flow-avh](https://github.com/petervanderdoes/gitflow-avh) installed on your machine

**Install git-flow:**
```bash
# macOS
brew install git-flow-avh

# Ubuntu / Debian
apt-get install git-flow

# Windows (Git Bash / WSL)
apt-get install git-flow
```

## Installation

```bash
# Clone this repo
git clone https://github.com/sinkerdphoutthavong/git-flow-skills.git

# Copy skill to Claude Code global skills directory
cp -r git-flow-skills/skills/git-daily ~/.claude/skills/git-daily
```

Restart Claude Code. The skill is now available in every project.

## Example Workflow

```
# 1. New repo — initialize git flow
flow init

# 2. Start a feature
feat start user-login

# 3. Code... commit and push progress
flow commit

# 4. Develop has moved forward — sync before finishing
flow sync

# 5. Finish the feature
feat done

# 6. See what's currently in flight
flow status

# 7. Start a release
rel start 1.0.0

# 8. Final tweaks
flow commit

# 9. Ship the release
rel done

# --- Bug found in production ---

# 10. Start a hotfix
hotfix start 1.0.1

# 11. Fix the bug
flow commit

# 12. Ship the hotfix
hotfix done
```

## Branch Strategy

```
main ──────────────────────────── production (releases + hotfixes tagged here)
  │
develop ───────────────────────── integration (features + bugfixes merge here)
  │
  ├── feature/<name> ──────────── new features (branch from develop)
  ├── bugfix/<name>  ──────────── bug fixes on develop (branch from develop)
  ├── release/<version> ────────── release prep (branch from develop → merges to main + develop)
  └── hotfix/<version>  ────────── urgent production fix (branch from main → merges to main + develop)
```

## Conventional Commit Prefixes

`flow commit` auto-selects the right prefix based on what changed:

| Prefix | When used |
|--------|----------|
| `feat:` | New feature or new endpoint |
| `fix:` | Bug fix |
| `enhance:` | Improvement to existing feature |
| `refactor:` | Code restructure, no behavior change |
| `docs:` | Documentation only |
| `chore:` | Build, config, deps, tooling |
| `test:` | Adding or fixing tests |
| `style:` | Formatting, linting |

## Best Practices Built In

- **Pull before branch** — `feat start`, `bugfix start`, `rel start`, `hotfix start` all pull the base branch first so you always start from latest code
- **Push before finish** — branch is pushed to origin before `git flow finish` so the remote is always up to date
- **Non-interactive finish** — `-m` flag is passed automatically on `rel done` and `hotfix done` so no editor pops up
- **Safe rebase** — `flow sync` uses `--force-with-lease` instead of `--force` to protect against overwriting teammates' work
- **Conflict safety** — never deletes a branch if there was a merge conflict

## License

MIT — see [LICENSE](LICENSE)
