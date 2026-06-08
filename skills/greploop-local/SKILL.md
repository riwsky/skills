---
name: greploop-local
description: >
  Iteratively improves your current local branch using the Greptile CLI (`greptile review`) until it
  reaches a 5/5 confidence score with zero findings — runs entirely locally with no PR, push, or
  webhook. Reviews the branch against its base in ~60s, applies the CLI's suggested fixes, commits,
  and re-reviews. Use as the fast inner loop *before* opening a PR, when the `greptile` CLI is
  installed. For looping on an already-open PR/MR/CL (triggering the bot, resolving review threads),
  use `greploop` instead.
license: MIT
compatibility: Requires git and the Greptile CLI (`greptile`) installed and authenticated (`greptile login`). Reviews the current branch against its base; uncommitted changes are ignored.
metadata:
  author: greptileai
  version: "1.0"
allowed-tools: Bash(greptile:*) Bash(git:*)
---

# Greploop (local)

Iteratively fix your **local branch** until the Greptile CLI gives a perfect review: 5/5 confidence,
zero findings. This is the local counterpart to [`greploop`](../greploop/SKILL.md):

- **`greploop-local` (this skill)** — the **inner loop**. Runs `greptile review` against your local
  committed branch in ~60s. No PR, no push, no webhook. Use it to get a change clean *before* you
  open a PR.
- **`greploop`** — the **outer loop**. Triggers the Greptile bot on an open PR/MR/CL, polls the
  check run, and resolves review threads. Use it once the change is up for review and you want the
  team-visible bot pass to go green.

## Inputs

- **Base branch** (optional): the branch to review against. Defaults to the repo's default branch.
  Pass through to `greptile review -b <branch>` when reviewing against something other than the
  default.

## Instructions

### 0. Preflight — is the CLI available and authenticated?

```bash
command -v greptile >/dev/null 2>&1 && greptile whoami
```

- If `greptile` is **not installed**, install it:
  ```bash
  npm i -g greptile
  # or:
  curl -fsSL https://greptile.com/cli/install | bash
  ```
- If `greptile whoami` reports **not signed in**, authenticate (one-time per device):
  ```bash
  greptile login
  ```
- If the CLI can't be installed or authenticated in this environment, **stop and point the user at
  [`greploop`](../greploop/SKILL.md)** (the webhook flow), which only needs `gh`/`glab`/`p4`.

### 1. Ensure the work is committed

`greptile review` reviews the **current branch against its base** and **ignores uncommitted
changes**. Before each review, make sure the work you want reviewed is committed:

```bash
git status --short          # any output here is NOT reviewed
git add -A && git commit -m "wip"   # commit (or stash) before reviewing
```

Also confirm you're on a feature branch with commits ahead of the base — if the branch has no
commits beyond the base, there's nothing to review.

### 2. Loop

Repeat the following cycle. **Max 5 iterations** to avoid runaway loops.

#### A. Run the review

```bash
greptile review --agent
```

- `--agent` (alias `--text`) emits each finding as plain text with a suggested fix — the format
  meant for an agent to act on. It also engages automatically when output is piped.
- Add `--json` instead if you prefer to parse structured output. **Note:** the public docs do not
  pin down the `--json` field names or the command's exit codes, so parse the output defensively
  (don't hard-code a schema or rely on a specific exit status) — read what's actually emitted.
- Add `-b <branch>` to review against a non-default base. `--diff` shows findings inline with the
  code; `--context <n>` adjusts surrounding lines.
- See [references/cli.md](references/cli.md) for the full command/flag list.

#### B. Parse the result

From the output, extract:

- **Confidence score** — a 0–5 scale (e.g. `4/5`) indicating merge safety.
- **Findings** — the list of catches, each with a severity and a suggested fix.

#### C. Check exit conditions

Stop the loop if **either** is true:

- Confidence is **5/5** AND there are **zero findings**.
- Max iterations reached (report the current state).

#### D. Apply fixes and commit

For each finding:

1. Read the file and understand the catch in context.
2. If actionable, apply the suggested fix (or a better one).
3. If it's a false positive, note why and skip it — there are no threads to resolve locally.

Then commit, so the next review sees the fix (uncommitted changes are ignored):

```bash
git add -A
git commit -m "address greptile findings (greploop-local iteration N)"
```

#### E. Re-review

Go back to step **A**. A fresh commit produces a fresh review. (`greptile review --resume` only
continues an *unfinished* review — it is not how you re-run after committing fixes.)

### 3. Report

After exiting the loop, summarize:

| Field            | Value                       |
| ---------------- | --------------------------- |
| Engine           | Greptile CLI (local)        |
| Base branch      | `<base>`                    |
| Iterations       | N                           |
| Final confidence | X/5                         |
| Fixes applied    | N                           |
| Remaining        | N (if any)                  |

Since this runs locally with no PR, the changes are sitting as commits on your branch — ready to
push and open a PR. Once the PR is up, `greploop` handles the team-visible bot pass.

## Output format

```
Greploop (local) complete.
  Engine:        Greptile CLI
  Base:          main
  Iterations:    2
  Confidence:    5/5
  Fixes applied: 6
  Remaining:     0
```

If not fully resolved:

```
Greploop (local) stopped after 5 iterations.
  Engine:        Greptile CLI
  Base:          main
  Confidence:    4/5
  Fixes applied: 9
  Remaining:     2

Remaining findings:
  - src/auth.ts:45 — "Consider rate limiting this endpoint"
  - src/db.ts:112 — "Missing index on user_id column"
```
