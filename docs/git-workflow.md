# Git workflow (how-to)

Step-by-step recipe for a change, from clean `main` to merged PR.
The short rules are in `AGENTS.md`.

This repo lives on `main` plus short-lived topic branches. **Never push
directly to `main`** — always go through a PR.

## 1. Start from a clean main

```bash
cd ~/Programming/parity
git checkout main
git pull --ff-only
git status              # working tree clean before branching
```

## 2. Verify the starting point

Before branching, confirm `HEAD` is aligned with `origin/main`. Step 1
guarantees this when followed in order, but it's easy to skip — e.g.
when work began on a previous feature branch that has since been
merged but is still checked out locally. The check below catches that
case without depending on memory:

```bash
git fetch origin
git log origin/main..HEAD --oneline   # must print nothing
```

If the output is non-empty, `HEAD` carries commits that are not in
`origin/main`. Branching here would bundle those commits into the new
PR. Resolve before continuing — typically by checking out `main` and
re-running step 1, or by stashing in-flight work and replaying it on a
branch cut from `main`.

## 3. Branch

```bash
git checkout -b <branch-name>
```

Naming convention (lowercase, hyphenated):

- `phase-N` for phase work (`phase-3`, `phase-4`, …)
- `feature/<slug>` for new features outside a phase
- `fix/<slug>` for bug fixes
- `chore/<slug>` for tooling, docs, cleanup

## 4. Code, test, lint

Iterate locally. Before committing, all three must pass cleanly with no
warnings:

```bash
cd backend
SECRET_KEY=test pytest
ruff check .
ruff format --check .
```

## 5. Commit

Match the established commit style: title `<topic>: <one-line summary>`,
body in 2–4 paragraphs that explain *what* changed and *why*. Phase
commits are titled `Phase N: <summary>`. Do **not** add any agent
signature or attribution — no `Co-Authored-By` trailer, no "Generated
with …" line, no tool/model footer. Commits and PRs carry no
authorship attribution to any AI agent.

Use a heredoc so multi-line formatting survives the shell:

```bash
git commit -m "$(cat <<'EOF'
Phase N: <summary>

<paragraph 1: what / why>

<paragraph 2: notable design choices, gotchas, test coverage>
EOF
)"
```

## 6. Push

```bash
git push -u origin <branch-name>
```

## 7. Open a PR

```bash
gh pr create --base main --title "<title>" --body "$(cat <<'EOF'
## Summary
- <3–5 bullets covering what this PR does and any design choices>

## Test plan
- [x] <checks you ran — pytest, ruff, manual curl flow, etc.>
EOF
)"
```

Title should match the commit title.

`gh` is authenticated on this host as `rtk94` via a stored personal
access token. If `gh` calls start failing on auth (token expired or
revoked), regenerate at https://github.com/settings/tokens with scopes
`repo` and `read:org`, then:

```bash
echo 'ghp_NEW_TOKEN' | gh auth login --hostname github.com --with-token
```

## 8. After the PR is merged

```bash
git checkout main
git pull --ff-only
git branch -d <branch-name>             # local cleanup
git push origin --delete <branch-name>  # remote cleanup, if not auto-deleted
```
