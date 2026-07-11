---
name: browser-use
description: "Drive Chrome/Chromium via DevTools: navigate, eval JS, screenshot, inspect."
---

# Browser Use

Automate a real Chrome/Chromium browser via the DevTools protocol using the
bundled helper `scripts/browser-tools.ts` — no MCP server required. Works on
Linux and macOS.

## Setup (once)

```bash
bun install                       # installs puppeteer-core + commander
# optional: compile a standalone binary
bun build scripts/browser-tools.ts --compile --target bun --outfile bin/browser-tools
```

Run directly with `bun scripts/browser-tools.ts <command>` (or `bin/browser-tools`
if you compiled it). The helper auto-detects `google-chrome`/`chromium` on PATH;
override with `CHROME_PATH=/path/to/chrome` or `--chrome-path`.

## Common commands

```bash
bun scripts/browser-tools.ts start --port 9222        # launch Chrome w/ remote debugging
bun scripts/browser-tools.ts start --profile          # copy your default profile first
bun scripts/browser-tools.ts nav <url>                # navigate the active tab
bun scripts/browser-tools.ts eval '() => document.title'   # run JS in the page
bun scripts/browser-tools.ts screenshot               # capture the active tab
bun scripts/browser-tools.ts console                  # dump console messages
bun scripts/browser-tools.ts network                  # dump network activity
bun scripts/browser-tools.ts content <url>            # fetch readable page content
bun scripts/browser-tools.ts search --content "<q>"   # find text on the page
bun scripts/browser-tools.ts inspect                  # list attached Chrome instances
bun scripts/browser-tools.ts kill --all --force       # stop debugging Chrome instances
```

`<command> --help` documents every flag. Use `start --profile` when a site needs
your logged-in session; a fresh profile triggers captchas/SSO checks on
login-heavy sites.

## Secret handling

Never print tokens/passwords from the DOM, network logs, or inputs. For token
checks, return shape only: present/absent, length, status code, account name.
