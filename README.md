# skills

Testing out a fork of [t3dotgg/tstack](https://github.com/t3dotgg/tstack),
adapted to how I work:

- **No pull requests.** Work happens on a branch, gets rebased onto `main` and
  reviewed locally, and lands when `main` fast-forwards to it.
- **One agent: Claude Code.** Reviews that used other providers' models now use
  Claude Code's `/code-review`. Codex and T3 Code specifics are gone.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `to-ready` | `/to-ready <what to build>` | Builds what you describe, verifying as it goes, then runs `ready` on it. |
| `ready` | `/ready` | Reviews the current branch with `/code-review` at a depth matched to its risk (up to 3 rounds), fixes what the branch got wrong, rebases and tidies, and checks what changed using the same rules as `land`, plus before/after shots for visual changes. Stops there, so you verify and land it yourself. |
| `before-after` | `/before-after` | Just the screenshots, with the repo's own before/after command if it has one. Otherwise shoots the working tree next to `main` (or a ref you name, like `HEAD`), with the differences boxed, and numbered when there are several (needs ImageMagick 7). No review or commits, so you can iterate before running `ready`. |
| `land` | "land it" | Syncs `main`, rebases the branch, tidies its history, and fast-forwards `main` right away. Docs and instructions get focused checks. Code gets one full check shared with `ready`. Clean rebases reuse it, and CI handles any post-landing checks. In Komla, it then trashes the workspace when nothing is left to do. |
| `headless-browser` | (automatic) | Lets agents drive a throwaway headless browser live with `playwright-cli`, or script it with Playwright, for screenshots, clicking through a flow, and testing. For your real, signed-in browser, agents use [browse](https://opencode.ai/product/browse) instead. |
| `desktop` | (automatic) | Lets agents run GUI apps on a virtual desktop you watch in Komla, with `komla desktop run`. |
| `electron` | (automatic) | Lets agents run an Electron app under `xvfb-run`, or on a desktop you watch, to test it, screenshot it, or drive it live. |
| `ui-ux` | (automatic) | A short set of pointers for modern, minimal UI and UX that conveys information clearly with low cognitive load. |
| `software-design` | (automatic) | A short set of pointers for simple, modular code: small interfaces that hide real work, splits in the right places, and nothing built before it's needed. Principles adapted from the `codebase-design` skill behind `/improve-codebase-architecture`. |
| `seo-content` | (automatic) | How to write guides, articles and landing pages people find through search or AI assistants: answer first, keep it short and scannable, and mention the product only after the answer. |
| `modernize` | "modernize" | Rebases an old branch and decides if it should still exist. |
| `zoom-out` | `/zoom-out` | Steps back from a project that grew by patches: finds what you really want from your past prompts, questions the big decisions, plans a 2-4x cut, and proves what it claims. Reports first, then asks whether to just go ahead. Adapted from a post on X. |
| `prune-agent-docs` | `/prune-agent-docs` | Audits the repo's agent-facing text, turns enforceable rules into lints and tests, then runs a blinded ablation eval to decide which instructions and skills to keep. Prompt by Lauren ([@poteto](https://x.com/poteto)). |
| `twitter-x-search` | `/twitter-x-search <question>` | For non-Grok agents: calls a headless Grok agent with a Twitter/X research prompt and returns that agent's answer. Grok should never run this skill. |
| `second-opinion` | `/second-opinion [agy\|claude\|both]` | Asks an agent that hasn't seen the conversation, through Antigravity (`agy -p`, the default) or Claude (`claude -p`), for an independent take on a decision, plan, idea, or work. Pass a model or effort when you want one. |
| `socratic-tutor` | "teach me <topic>" | Structured Socratic tutoring to mastery: diagnostic placement, a 0–5 skill map, one-question-at-a-time teaching with spaced review, and a final assessment. From [janestreet/agent_skills](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor). |

Every skill targets the repo's default branch (`main` or `master`). To use
another base branch, pass `--base <branch>` (for example
`/land --base release`), or just say "land onto `dev`". The skills pass it on
to each other.

Some skills call others. Install the ones they need too:

- `to-ready` uses `software-design` and `ready`.
- `ready` uses `land` and `before-after`, plus your agent's built-in code and
  security review (`/code-review` and `/security-review` in Claude Code).
- `before-after` uses `land` (for picking the base) and whichever of
  `headless-browser`, `electron`, or `desktop` fits the app.
- `desktop` uses `headless-browser`, and `electron` uses `headless-browser`
  and `desktop`.
- `modernize` refers to `land`.
- `zoom-out` uses `second-opinion`, and hands off to `to-ready` or `ready`.

## A `verify` skill per repo

The skills here are general. How to check a change is not, so each repo keeps
that in its own `.claude/skills/verify/SKILL.md`, and `to-ready`, `ready` and
`before-after` use it. A repo can nest several, such as one per app. Keep it
short, and point at scripts and docs rather than repeating them:

- how to start the app beside other worktrees, and stop it
- how to sign in, seed data, and reach a given state
- how to look at it and click through it, and which tests cover what
- the before/after command, for repos with a UI
- what not to touch, such as real data or anything that costs money

Without one, `ready` works out how to verify and proposes a skill in its
hand-off.

## Changes from upstream

Forked from tstack at
[`7de017b`](https://github.com/t3dotgg/tstack/commit/7de017b). To see what
changed since, compare upstream's `7de017b..main`.

| Upstream | Here |
|---|---|
| `full-send`, `full-stop` | Dropped. `to-ready` does the same work, and stops before fast-forwarding `main`. |
| `sol-loop` | Dropped. `ready` reviews with `/code-review` instead. |
| `council` | Dropped. |
| `file-pr` | Folded into `land` as commit message rules, since commits land as they are. |
| `babysit-pr` | Its rebase and merge rules are in `land`. PR, CI, and review bot watching is dropped, along with `pr-wait`. |
| `modernize` | Kept, for branches instead of PRs. `CLOSE` is now `DROP`. |
| `takeover`, `leaving-pr-comments` | Dropped. |
| `agents/openai.yaml` | Dropped (Codex only). |

## Install

```bash
git clone https://github.com/tordrt/skills
mkdir -p ~/.claude/skills
cp -R skills/skills/* ~/.claude/skills/
```

Copying only adds skills. If you installed an older version, delete the ones
this repo dropped, such as `~/.claude/skills/review-loop`.

## Requirements

- `git`. `land` handles a `main` that is checked out in another worktree, and
  bare-repo worktree setups.
- For `headless-browser`: Playwright and `@playwright/cli` installed globally,
  with their browsers (`npm i -g playwright @playwright/cli && npx playwright install --with-deps chromium && playwright-cli install-browser chrome-for-testing`).
  Optionally, [browse](https://opencode.ai/product/browse) and its extension in
  a Chromium-family browser, for using your own signed-in Chrome.
- For `desktop`: Komla (formerly Baton), with `tigervnc-standalone-server`,
  `novnc` and `websockify` on the machine.
- For `electron`: `xvfb` on Linux machines without a display.
- For `second-opinion`: `agy` signed in with a Google account, and/or
  `claude` signed in with a Claude plan.

## Make them yours

Put personal settings, like not pushing when landing, in your `CLAUDE.md`, so
you can update the skills without losing them.

## Prompts

- [ai-subscription-prompts.md](ai-subscription-prompts.md): High-leverage autonomous prompts for turning spare or expiring AI subscription capacity into codebase, performance, and workflow improvements.

## License

[MIT](LICENSE), from upstream.
