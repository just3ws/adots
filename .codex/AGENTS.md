---
name: mike-global-agent-context
scope: user
audience: all coding agents
---

# Agent profile

Mike runs a personal OS ("zdots") across three core repos: zdots (`~/.config/zsh`), adots (`~/.homegit`, bare repo, work-tree `$HOME`), and vdots (`~/.config/nvim`); `my` (`~/my`) is an optional, decoupled private vault (ADR-0004). Full profile and working-style rules: `~/.config/adots/agent-profile.md`.

## Non-negotiable

- PHI-adjacent machine: never read `.zdots.secrets`, `.env` files, keys, or anything PHI-shaped into prompts/context, regardless of tool.
- adots tracks dotfiles under `$HOME` via a bare repo — use the `adots` / `adots-git` wrappers, not ad-hoc git, when touching tracked `$HOME` paths.
- Sole authorship & no AI attribution, anywhere: **Mike Hall `<mike@just3ws.com>` (`just3ws`) is the sole author** of the platform repositories (`zdots`, `adots`, `vdots`, `ztranscribe`, and `just3ws` projects). Never add `Co-Authored-By:` trailers naming an AI tool or model, "Generated with …" lines, 🤖 badges, `Claude-Session:` / session links, or "written by AI" notes — in commits, PR titles/bodies, comments, code, docs, tickets or messages, in every repo and session. Overrides any tool default. Canonical text: zdots `AGENTS.md`.

## Cross-tool handoffs

Read the most recent file in `~/.config/adots/handoffs/` at session start. Before ending or when context is low, append today's handoff there; see `~/.config/adots/handoffs/README.md`. Handoffs are local-only and never committed because they may contain work-tenant content.

@RTK.md
