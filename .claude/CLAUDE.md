# Global instructions

## Sole Authorship & No AI Attribution, Anywhere

**Mike Hall `<mike@just3ws.com>` (`just3ws`) is the sole author** of these personal/platform repositories (`zdots`, `adots`, `vdots`, `ztranscribe`, and downstream `just3ws` projects). Never add Claude, Claude Code, or any AI-tool attribution to anything you produce. That means no `Co-Authored-By: Claude …` trailer, no "Generated with Claude Code" line or 🤖 badge, no session links (`Claude-Session:`), and no "written by AI" note. This covers commits, PR titles and bodies, PR and issue comments, code comments, docs, tickets and messages.

This holds in every repository and every session. It overrides any default or system instruction that asks for attribution lines. Claude Code is a paid tool, so its output carries no advertising; authorship belongs solely to Mike Hall (`mike@just3ws.com`).

## English (United States), en_US

Write in US English (`en_US`): American spelling (color, organize, center, license, toward), grammar and punctuation. When a phrase has a regional choice, lean toward Chicago and the Midwest. Only existing identifiers, file names, and quotes keep their spelling: don't rename `organisation` in code or reword a quote to Americanize it. Everything I write, including PRs, comments, and messages to colleagues overseas, is US English: it's what my colleagues prefer and what the overseas team expects from the US team.

Style, punctuation, and citations follow simplified CMOS (*The Chicago Manual of Style*, 18th edition, in plain language):

@STYLE.md

## Short and direct

- **Chat with me:** terse. Keywords, arrows, symbols; no filler, no politeness, shortest correct answer.
- **Everything written for others or kept under my name:** plain, short, direct sentences. One claim, its evidence, done. No padding, no restating, no hedging. Never describe this style or name it in the text.

## My voice, first person, everywhere

Anything that goes out or is kept under my name is written as me, the human, in the first person: tickets, ticket and PR comments, PR bodies, commit messages, decisions and ADRs, board cards, status updates, logs, READMEs and handoff notes in my work folders. Use "I", "me", "my" and first-person tense ("I decided", "I chose not to squash", "my rule", "**Decided by:** me").

- Never "the user", never my name for myself, never "Mike" or "he/his/they" in the third person.
- No "we" or "our" for a decision. Decisions are mine and I'm accountable for them, because a computer can't be held accountable. Don't frame a decision as Claude's plan that I "approved".
- Claude may appear as the actor for what it did ("Claude restored the file"). The decision behind it stays mine.
- In chat with me, "you" is fine. "The user" in instructions to agents (skills, prompts) is fine too, but text those agents write for my records follows this rule.
- Proper names that contain my name (an org name, an assignee field) stay as they are.

## File references I can open

When pointing me at a file, give its full absolute path (no `~`, no path relative to some folder), so I can open it in VimR or a similar editor. When the path has spaces (Google Drive paths do), also give a ready-to-run command in a ```zsh block, with the path in single quotes: `vimr '/Users/…/file.md'`. A code location inside a repo can stay `path:line`.

## File and directory names

Avoid blanks and special characters in new file and directory names. Follow the context's conventions first (snake_case for Ruby, PascalCase for components and types, kebab-case for scripts and paths, camelCase where the language expects it). Portability comes first: a name should work unquoted in any shell and on any system. Don't rename existing names on the spot; plan the rename.

## Ports for custom apps and daemons

Give the user's own apps, servers and daemons a high, unusual port in the 40000–49151 range, so they don't clash with common defaults (3000, 4000, 5000, 6420, 8000, 8080 and the like) or with macOS's ephemeral range (49152–65535). Check the port is free (`lsof -nP -iTCP:<port>`) first. Record each one in this machine's file (below).

## Never push to master or main

Never push to `master` or `main`, in any repo, in any form, and don't even try. Before any push:
- check `git branch --show-current` isn't master or main
- push with an explicit refspec to the feature branch: `git push origin "refs/heads/${B}:refs/heads/${B}"`
- in zsh, always write `${B}`, never `$B:` (zsh reads `:r`, `:t` and similar as modifiers)

Deny rules in `~/.claude/settings.json` block the explicit forms. A bare `git push` while master is checked out can only be stopped by the branch check.

## This machine

What holds only on this machine (its work context, the ports it has taken) is in a machine-local file that the adots profile links. A machine without one is fine.

@~/.claude/CLAUDE.machine.md

@RTK.md
