# greptile skills

[Agent Skills](https://agentskills.io) for automated PR review workflows, packaged as a Claude Code
plugin. Supports GitHub, GitLab, and Perforce. Requires `git` + `gh` CLI (GitHub), `glab` CLI
(GitLab), or `p4` CLI (Perforce).

## Skills

| Skill | Description |
|-------|-------------|
| [`check-pr`](skills/check-pr/) | Check a PR/MR/CL for unresolved comments, failing checks, incomplete description. Fix and resolve. |
| [`greploop`](skills/greploop/) | Loop: trigger Greptile review, fix comments, re-review — until 5/5 confidence and zero comments. |

Both skills auto-detect the platform (GitHub, GitLab, or Perforce) from the environment.

## Requirements

| Platform | CLI tool | Install |
|----------|----------|---------|
| GitHub | `gh` | [cli.github.com](https://cli.github.com) |
| GitLab | `glab` | [gitlab.com/gitlab-org/cli](https://gitlab.com/gitlab-org/cli) |
| Perforce | `p4` | [perforce.com/downloads](https://www.perforce.com/downloads/helix-command-line-client-p4) |

Authenticate before use: `gh auth login`, `glab auth login`, or configure `P4PORT`/`P4USER`/`P4CLIENT` for Perforce.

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
```

(With the manual symlink install they're invoked unqualified — `/check-pr`, `/greploop`.) If no
PR/MR/CL number is given, both skills auto-detect the PR/MR for the current branch, or the pending
changelist for Perforce.

For self-hosted GitLab instances whose hostname doesn't contain "gitlab", pass `--vcs gitlab`
explicitly. For Perforce, pass `--vcs perforce` if auto-detection fails.

## License

MIT
