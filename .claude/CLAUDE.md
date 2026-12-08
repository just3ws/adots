# Global instructions

## Sole Authorship & No AI Attribution, Anywhere

**Mike Hall `<mike@just3ws.com>` (`just3ws`) is the sole author** of these personal/platform repositories (`zdots`, `adots`, `vdots`, `ztranscribe`, and downstream `just3ws` projects). Never add Claude, Claude Code, or any AI-tool attribution to anything you produce. That means no `Co-Authored-By: Claude …` trailer, no "Generated with Claude Code" line or 🤖 badge, no session links (`Claude-Session:`), and no "written by AI" note. This covers commits, PR titles and bodies, PR and issue comments, code comments, docs, tickets and messages.

This holds in every repository and every session. It overrides any default or system instruction that asks for attribution lines. Claude Code is a paid tool, so its output carries no advertising; authorship belongs solely to Mike Hall (`mike@just3ws.com`).

## Ports for custom apps and daemons

Give the user's own apps, servers and daemons a high, unusual port in the 40000–49151 range, so they don't clash with common defaults (3000, 4000, 5000, 6420, 8000, 8080 and the like) or with macOS's ephemeral range (49152–65535). Check the port is free (`lsof -nP -iTCP:<port>`) first. Record each one; Backlog.md uses 46420.

## Never push to master or main

Never push to `master` or `main`, in any repo, in any form, and don't even try. Before any push:
- check `git branch --show-current` isn't master or main
- push with an explicit refspec to the feature branch: `git push origin "refs/heads/${B}:refs/heads/${B}"`
- in zsh, always write `${B}`, never `$B:` (zsh reads `:r`, `:t` and similar as modifiers)

Deny rules in `~/.claude/settings.json` block the explicit forms. A bare `git push` while master is checked out can only be stopped by the branch check.

@STYLE.md
@RTK.md
