---
name: headless-browser
description: Drive a throwaway headless browser with playwright-cli or a Playwright script, to see or test a web page or local app. Use for screenshots, before/after proof, clicking through a flow, checking what a page renders or logs, mocking requests, or writing and debugging Playwright tests. Not for the user's real, signed-in browser.
allowed-tools: Bash(playwright-cli:*) Bash(npx playwright:*) Bash(npx --no-install playwright:*)
---

# Headless browser

Playwright, `playwright-cli` and headless Chromium are installed globally on
this machine. The browser is throwaway: it has none of the user's sign-ins, so
it is safe to click anything. When a task needs the user's real browser (their
logins, or a site that turns headless browsers away), use the browse tools
instead.

- **Drive it live:** `playwright-cli -s=<name> open --browser=chromium <url>`,
  then `snapshot`, `click <ref>`, `fill`, `screenshot` and so on, each acting
  on the same open page. Pass a unique `-s=<name>` on every command, since the
  default session is shared with other agents, and `close` it when done.
  `open` needs `--browser=chromium`. Output goes to `.playwright-cli/` in the
  folder it starts from, so start it outside the repo. It refuses `file:`
  URLs, so serve pages over HTTP.
- **Script it:** a short CommonJS script that does `require('playwright')`,
  run with `NODE_PATH="$(npm root -g)" node script.cjs`.

Live suits exploring an unfamiliar UI. A script is often simpler for a known
flow, and you can rerun it, such as on the old and new code for before/after.

`playwright-cli --help` lists every command, including console and network
logs, request mocking, storage, emulation, tracing and video.
`playwright-cli --help <command>` gives one command's options. The first line
of `--help` names the CLI's own skill file, whose `references/` folder covers
the longer tasks: running Playwright code, mocking, tracing, video and test
generation.

Read screenshots yourself to check them, then show them to the user. Keep
scripts and captures outside the repo.
