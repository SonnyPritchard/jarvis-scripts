# Tools Reference

External CLIs the included skills rely on. Install as needed.

## markitdown
Convert files (PDF, Office, HTML, media) to Markdown. Used by `markdown-converter`.

```bash
uvx markitdown input.pdf -o output.md   # no install needed via uvx
```

## yt-dlp + ffmpeg
Download video/audio/subtitles/transcripts. Used by `video-transcript-downloader`.

```bash
sudo apt install -y ffmpeg
pipx install yt-dlp        # or: pip install --user yt-dlp
```

## browser-tools (bundled)
Standalone Chrome DevTools helper — no MCP required. Used by `browser-use`.

```bash
bun scripts/browser-tools.ts --help
# needs google-chrome or chromium on PATH (or set CHROME_PATH)
```

## gh (GitHub CLI)
PRs, issues, CI, releases. Used by `github-deep-review`.

```bash
gh pr view <n> --json number,title,state,author,body,comments,files,reviews
gh pr diff <n> --patch
gh issue view <n> --json number,title,state,author,body,comments,labels
```
