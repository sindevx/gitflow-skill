# git-flow-skills

A Claude Code skill that gives you short trigger phrases for your entire daily git flow workflow — no more typing long git commands.

## What It Does

Type a short phrase in Claude Code and it handles the full git flow operation for you.

| You type | What happens |
|----------|-------------|
| `flow init` | Initialize git flow on the repo, push `main` + `develop` to origin |
| `flow commit` | Stage all → auto conventional commit message → push current branch |
| `feat start <name>` | `git flow feature start` → push to origin |
| `rel start <version>` | `git flow release start` → push to origin |
| `hotfix start <version>` | `git flow hotfix start` (off main) → push to origin |
| `feat done` | Push feature → merge to develop → push develop → delete local |
| `rel done` | Push release → merge to main + develop → push all + tags → delete local |
| `hotfix done` | Push hotfix → merge to main + develop → push all + tags → delete local |

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- [git-flow](https://github.com/nvie/gitflow) installed on your machine

**Install git-flow:**
```bash
# macOS
brew install git-flow-avh

# Ubuntu / Debian
apt-get install git-flow

# Windows (via Cygwin or WSL)
apt-get install git-flow
```

## Installation

Copy the skill into your Claude Code global skills directory:

```bash
# Clone this repo
git clone https://github.com/<your-username>/git-flow-skills.git

# Copy skill to Claude Code
cp -r git-flow-skills/skills/git-daily ~/.claude/skills/git-daily
```

That's it. The skill is available in every project from your next Claude Code session.

## Example Workflow

```
# 1. Start a new project
flow init

# 2. Start a feature
feat start user-login

# 3. Work on code... then commit and push
flow commit

# 4. Finish the feature
feat done

# 5. Start a release
rel start 1.0.0

# 6. Final tweaks
flow commit

# 7. Ship the release
rel done

# --- Production bug found ---

# 8. Start a hotfix
hotfix start 1.0.1

# 9. Fix the bug
flow commit

# 10. Ship the hotfix
hotfix done
```

## Conventional Commit Prefixes

`flow commit` auto-selects the right prefix based on what changed:

| Prefix | When used |
|--------|----------|
| `feat:` | New feature or endpoint |
| `fix:` | Bug fix |
| `enhance:` | Improvement to existing feature |
| `refactor:` | Code restructure, no behavior change |
| `docs:` | Documentation only |
| `chore:` | Build, config, deps, tooling |
| `test:` | Adding or fixing tests |
| `style:` | Formatting, linting |

## Branch Strategy

```
main       ← production releases + hotfixes
develop    ← integration branch for features
feature/*  ← individual feature work
release/*  ← release preparation
hotfix/*   ← urgent production fixes
```

## License

MIT — see [LICENSE](LICENSE)
