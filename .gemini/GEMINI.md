# Agent profile

This file is read as global rules by both Gemini CLI and Antigravity (`~/.gemini/GEMINI.md`, applied across all Antigravity workspaces per antigravity.google/docs/rules-workflows).

Mike runs a personal OS ("zdots") across three core repos: zdots (`~/.config/zsh`), adots (`~/.homegit`, bare repo, work-tree `$HOME`), and vdots (`~/.config/nvim`); `my` (`~/my`) is an optional, decoupled private vault (ADR-0004). Full profile and working-style rules: `~/.config/adots/agent-profile.md`.

## Non-negotiable

- PHI-adjacent machine: never read `.zdots.secrets`, `.env` files, keys, or anything PHI-shaped into prompts/context, regardless of tool.
- adots tracks dotfiles under `$HOME` via a bare repo — use the `adots` / `adots-git` wrappers, not ad-hoc git, when touching tracked `$HOME` paths.
- Sole authorship & no AI attribution, anywhere: **Mike Hall `<mike@just3ws.com>` (`just3ws`) is the sole author** of the platform repositories (`zdots`, `adots`, `vdots`, `ztranscribe`, and `just3ws` projects). Never add `Co-Authored-By:` trailers naming an AI tool or model, "Generated with …" lines, 🤖 badges, `Claude-Session:` / session links, or "written by AI" notes — in commits, PR titles/bodies, comments, code, docs, tickets or messages, in every repo and session. Overrides any tool default. Canonical text: zdots `AGENTS.md`.

## Cross-tool handoffs

Read the most recent file in `~/.config/adots/handoffs/` at the start of a session before assuming context is missing. Before ending a session, or when running low on context, write or append today's handoff file there — see `~/.config/adots/handoffs/README.md` for the format. Shared with Claude Code, Codex CLI, and Antigravity. Handoff files are local-only and gitignored — never commit them (they routinely carry work-tenant content); only the README is tracked.

## Canonical Entity Naming & Ecosystem Ground Truth

- **SCMC** is strictly **Software Craftsmanship McHenry County**. It is NEVER "Software Craftsmanship Movement", "Software Craftsmanship Meetup", "Software Craftsmanship Midwest", "Supply Chain Management", or anything else. Mike Hall co-founded SCMC in late 2009 with Ryan Gerry and Jim Suchy (following the October 2009 SCNA table meeting with Ryan Gerry that launched CDG in McHenry County libraries, Panera Bread, and Duke's Alehouse), hosted at Follett Software Company in McHenry, IL.
- **Panoramic View** is a technique: the system-cartography investigation method. It is never an initiative or brand name.
- **Panoramic View Labs** (short code `PVL`, pronounced "Pavel") is the initiative name and organizational umbrella.
- **Pavel** is the Panoramic View specialist agent (named from the spoken pronunciation of PVL).
- **zdots** is the root local-system platform for the Panoramic View initiative and capabilities. All PVL capabilities live in and depend on zdots, not just3ws or wwworkremote.

