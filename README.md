# greptile skills

[Agent Skills](https://agentskills.io) for automated PR review workflows, packaged as a Claude Code
plugin. Supports GitHub, GitLab, and Perforce. Requires `git` + `gh` CLI (GitHub), `glab` CLI
(GitLab), or `p4` CLI (Perforce).

## Skills

| Skill | Description |
|-------|-------------|
| [`check-pr`](skills/check-pr/) | Check a PR/MR/CL for unresolved comments, failing checks, incomplete description. Fix and resolve. |
| [`greploop`](skills/greploop/) | Loop: trigger Greptile review on an open PR/MR/CL, fix comments, re-review — until 5/5 confidence and zero comments. |
| [`greploop-local`](skills/greploop-local/) | Loop using the Greptile **CLI** on your local branch — review, fix, re-review until 5/5, no PR/push/webhook. The fast pre-PR inner loop. |

`check-pr` and `greploop` auto-detect the platform (GitHub, GitLab, or Perforce) from the
environment. `greploop-local` runs entirely through the Greptile CLI.

## Which loop?

Two loops, two moments:

- **Inner loop — [`greploop-local`](skills/greploop-local/) (CLI):** runs `greptile review` against
  your **local committed branch** in ~60s. No push, no webhook, no PR required. Use it to get a
  change clean *before* you open a PR — fastest iteration.
- **Outer loop — [`greploop`](skills/greploop/) / [`check-pr`](skills/check-pr/) (webhook):** operate
  on the actual PR/MR/CL — trigger the Greptile bot, poll its check run, and resolve review threads.
  Team-visible. Use once the change is up for review.

Same review engine either way; the CLI just skips the push → webhook → poll round-trip.

## Requirements

| Platform / tool | CLI tool | Install |
|----------|----------|---------|
| GitHub | `gh` | [cli.github.com](https://cli.github.com) |
| GitLab | `glab` | [gitlab.com/gitlab-org/cli](https://gitlab.com/gitlab-org/cli) |
| Perforce | `p4` | [perforce.com/downloads](https://www.perforce.com/downloads/helix-command-line-client-p4) |
| Greptile CLI (for `greploop-local`) | `greptile` | `npm i -g greptile` — see [greptile.com/cli](https://www.greptile.com/cli) |

Authenticate before use: `gh auth login`, `glab auth login`, configure
`P4PORT`/`P4USER`/`P4CLIENT` for Perforce, or `greptile login` for the Greptile CLI.

## Install

This repo is a Claude Code plugin marketplace. Add the marketplace, then install the plugin:

```
/plugin marketplace add greptileai/skills
/plugin install greptile@greptile
```

That's it — no clone, no symlinks. The plugin bundles every skill under [`skills/`](skills/).

### Manual install (without the marketplace)

For Claude Code versions without plugin support, clone the repo and symlink each skill into your
skills directory so Claude Code finds it at `~/.claude/skills/<skill-name>/SKILL.md`:

```bash
git clone https://github.com/greptileai/skills.git ~/.claude/greptile-skills
ln -s ~/.claude/greptile-skills/skills/check-pr ~/.claude/skills/check-pr
ln -s ~/.claude/greptile-skills/skills/greploop ~/.claude/skills/greploop
```

## Usage

Installed as a plugin, the skills are namespaced under the plugin name:

```
/greptile:check-pr 123
/greptile:greploop
/greptile:greploop-local
```

(With the manual symlink install they're invoked unqualified — `/check-pr`, `/greploop`,
`/greploop-local`.) If no PR/MR/CL number is given, `check-pr` and `greploop` auto-detect the PR/MR
for the current branch, or the pending changelist for Perforce; `greploop-local` reviews whatever
branch you're on against its base.

For self-hosted GitLab instances whose hostname doesn't contain "gitlab", pass `--vcs gitlab`
explicitly. For Perforce, pass `--vcs perforce` if auto-detection fails.

## License

MIT
