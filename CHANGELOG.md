---
summary: Timeline of changes to this agent-config starter.
---

# Changelog

## Unreleased — Fork Cleanup
- Stripped the fork down to a portable Claude Code + Linux starter: kept `frontend-design`, `create-cli`, `github-deep-review`, `markdown-converter`, `video-transcript-downloader`, and a rewritten `browser-use`; removed the macOS-, machine-, and OpenClaw-specific skills, dead skill symlinks, and steipete-specific scripts/docs.
- Rewrote `AGENTS.MD` to generic hard rules and `sync-skills` to a single-repo Claude Code mirror (per-skill links + `~/.claude/CLAUDE.md` pointer).
- Made `browser-tools.ts` detect Chrome/Chromium on Linux (platform-aware default + `CHROME_PATH`/`--chrome-path` override) and simplified CI to the remaining content.
