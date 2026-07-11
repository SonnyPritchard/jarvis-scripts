# jarvis-scripts

A personal agent-config starter for **Claude Code** on **Linux**: shared hard
rules, a small library of portable workflow *skills*, and dependency-light helper
scripts.

Originally forked from [steipete/agent-scripts](https://github.com/steipete) and
stripped down to the portable core — his machine-, macOS-, and OpenClaw-specific
skills were removed so this can grow around your own setup.

## Layout

- `AGENTS.MD` — shared hard rules loaded into every agent session (git/commit
  conventions, secrets hygiene, PR/CI etiquette). Linked to `~/.claude/CLAUDE.md`.
- `skills/` — reusable workflow skills. Each `skills/<name>/SKILL.md` has YAML
  front matter with a short `description` that acts as a routing trigger.
- `scripts/` — portable helpers (`sync-skills`, `validate-skills`, `committer`,
  `browser-tools.ts`, `docs-list.ts`, `trash.ts`).
- `hooks/` — `pre-commit` guardrail that runs skill validation.
- `docs/` — reference notes.

## Setup

```bash
# 1. Install JS deps used by helper scripts (browser-tools).
bun install

# 2. Wire skills + rules into Claude Code (idempotent; re-run after changes).
scripts/sync-skills

# 3. (optional) Enable the skill-validation pre-commit hook.
git config core.hooksPath hooks
```

`sync-skills` creates one symlink per skill under `~/.claude/skills/<name>` and
points `~/.claude/CLAUDE.md` at `AGENTS.MD`. Claude Code discovers skills by their
`description`; when your task matches, it loads that skill's body.

## Included skills

| Skill | What it does |
|-------|--------------|
| `frontend-design` | Guidance for building distinctive, non-generic UIs |
| `create-cli` | Design CLI surface area (args, flags, help, output, errors) |
| `github-deep-review` | Evidence-first, code-aware PR/issue review methodology |
| `markdown-converter` | Convert PDF/Office/HTML/media to Markdown via `markitdown` |
| `video-transcript-downloader` | Fetch transcripts/audio/video via `yt-dlp` |
| `browser-use` | Drive Chrome/Chromium via DevTools (`scripts/browser-tools.ts`) |

## Adding a skill

Create `skills/<name>/SKILL.md`:

```yaml
---
name: my-skill
description: "Short generic trigger phrase."
---

Terse, operational body. Put repeatable commands in scripts/<name>/scripts/.
```

Then `scripts/validate-skills` and `scripts/sync-skills`.

## Helpers

- `scripts/sync-skills` — build/refresh the Claude Code skill mirror + rules pointer.
- `scripts/validate-skills` — check every `SKILL.md` front matter (Ruby).
- `scripts/committer` — stage exactly the listed files, enforce a message, validate.
- `scripts/browser-tools.ts` — standalone Chrome DevTools CLI (`start`, `nav`,
  `eval`, `screenshot`, `console`, `network`, `inspect`, `kill`).
- `scripts/docs-list.ts` — walk `docs/`, enforce front matter, print summaries.
- `scripts/trash.ts` — move paths to the XDG trash instead of `rm`.
