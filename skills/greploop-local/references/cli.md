# Greptile CLI reference

The [Greptile CLI](https://www.greptile.com/cli) runs Greptile's code review on your **local
branch** — the same engine and repo context as the GitHub/GitLab review bot, in ~60s, with no PR,
push, or webhook. It compares the current branch against its base (typically `main`) and reviews the
unmerged commits. **Uncommitted changes are ignored** — commit before reviewing.

## Install

```bash
curl -fsSL https://greptile.com/cli/install | bash
# or
npm i -g greptile

greptile --version   # verify
```

## Auth (once per device)

```bash
greptile login     # sign in with your Greptile account
greptile whoami     # show signed-in account + org membership
greptile logout     # sign out on this device
```

The CLI uses account-based login, not an API key. Requires a Greptile account and a local git repo
with commits.

## Commands

| Command | Purpose |
|---|---|
| `greptile review` | Review the current branch against its base |
| `greptile review show` | Reopen a previous review |
| `greptile login` / `logout` / `whoami` | Auth + account |
| `greptile update` | Update the CLI to the latest version |

## `greptile review` flags

| Flag | Purpose |
|---|---|
| `-b, --branch=<BRANCH>` | Set the base branch (defaults to the repo default) |
| `--resume` | Continue the latest **unfinished** review (not a re-run after fixes) |
| `--diff` | Show findings inline with the relevant code |
| `--context=<LINES>` | Surrounding code lines (default: 15) |
| `--json` | Machine-readable output |
| `--text` / `--agent` | Plain text; `--agent` is an alias for `--text`. Emits each catch + a suggested fix for an agent to apply. Auto-engages when output is piped. |
| `--width=<COLUMNS>` | Output width |
| `--no-color` | Disable color |

## Output

Each review includes a **confidence score on a 0–5 scale** (merge safety) plus severity-rated
findings with suggested fixes.

**Caveats for scripting:** the public docs document the 0–5 confidence score on the product page but
do **not** restate it in the CLI flag reference, and they do **not** document the `--json` schema or
the command's exit codes. Anyone gating on output (e.g. "fail if confidence < 5") should inspect the
actual `--json`/`--agent` payload empirically rather than assuming field names or exit statuses.
