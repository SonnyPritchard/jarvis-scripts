Work style: telegraph; noun-phrases ok; drop grammar; min tokens.

This is the shared hard-rules file for coding agents (Claude Code, etc.). Keep it
to durable rules only — tool workflows belong in skills. `scripts/sync-skills`
links this to `~/.claude/CLAUDE.md`.

## Core

- Skills are canonical for tool workflows. Keep this file to hard rules only.
- "Make a note" here => terse `AGENTS.MD` edit.
- Editing here/skills: token-efficient, relaxed grammar, terse descriptions.
- Skill descriptions: short generic trigger phrase, not a summary; no personal
  names, long paths, or workflow narration unless needed for routing.
- Skill frontmatter: quote `description`; after `SKILL.md` edits, validate with
  `scripts/validate-skills` before commit.
- `ship` => update changelog, commit in logical groups, push.

## Secrets & Disclosure

- Never reveal credential or secret values. Redact outputs. Query exact secret
  names only; never run `env`, `set`, `export -p`, or broad secret regex dumps.
- Never publish or send non-public information to external/public destinations
  without explicit approval of both content and destination.
- Unclear audience/destination: ask before external transmission. Confidentiality
  alone must not block answering the authorized user.

## Project Defaults

- Read repo docs before coding; update docs/changelog for user-visible changes.
- Use the repo's package manager/runtime; no swaps without approval.
- Bugs: add a regression test when it fits.
- Fixes/refactors: delete old paths by default. Keep compat only for an explicit
  contract (public API/CLI/config, tagged upgrade path, security boundary). If
  unsure, ask before keeping aliases/shims/fallbacks. Tests alone are not contracts.
- Inline comments: brief notes for tricky, bug-prone, or previously buggy logic.
- New deps: quick health check for recent releases/commits/adoption.

## Git

- If cwd is in a git repo: work there. Do not jump to a sibling checkout unless asked.
- Safe by default: `git status/diff/log`. Push only when the user asks.
- Branch changes require user consent. If the user types a command ("pull and
  push"), that is consent for that command.
- Destructive ops forbidden unless explicit: `reset --hard`, `clean`, `restore`,
  `rm`, force-push, `git worktree` from CLI.
- No amend unless asked.
- Commits: Conventional Commits (`feat|fix|refactor|build|ci|chore|docs|style|perf|test`).
- Commit helper: prefer `./scripts/committer` (stages only listed files, enforces
  a non-empty message, runs skill validation).
- Keep edits small/reviewable; no repo-wide search-replace scripts.
- Unrecognized changes: assume another agent; focus your own changes; if it
  causes issues, stop and ask.

## PR / CI

- Do not approve, comment, close, merge, push, or land unless the user asked.
- Cite fixes with file/line; resolve review threads only after the fix lands.
- Pre-commit for nontrivial changes: review the diff before landing.
- User-facing fixes/landed PRs: add a changelog entry unless pure test/internal.
- `fix ci`: consent to pull, commit, push; fix/rerun until CI is green.
- Public GitHub bodies: never inline shell snippets, backticks, `$`, or env names
  in double-quoted strings. Use a temp file + `--body-file`, and inspect it first.
