---
name: twitter-x-search
description: For non-Grok agents only. Delegate a Twitter/X research question to a headless Grok agent (`grok --prompt-file`), then return that agent's answer to the caller. Use when a non-Grok agent needs posts, accounts, threads, reactions, or real-time discussion on X/Twitter, or when running /twitter-x-search. Grok must never invoke this skill — search X with its own tools instead.
---

# Twitter / X search

**If you are Grok: stop.** Do not run this skill. Search X with your own tools.

For non-Grok agents: call a headless Grok agent for the Twitter/X question, then
return its answer unchanged. Do not answer the question yourself.

1. Write a prompt that includes the caller's question and: search it on X with
   your X tools; cite post URLs or handles; read-only — never post, like,
   follow, DM, or change anything.
2. Run `grok --cwd /tmp --no-subagents --prompt-file <temp-file>`.
   On failure, return the error.
3. Hand stdout back to the caller as-is.
