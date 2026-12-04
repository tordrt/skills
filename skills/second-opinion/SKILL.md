---
name: second-opinion
description: Get an independent second opinion on a decision, plan, idea, or piece of work from another agent that hasn't seen the conversation, through Antigravity (`agy -p`) or Claude (`claude -p`). Use when the user asks for a second opinion, a sanity check, or another agent's or model's take, or runs /second-opinion [agy|claude|both].
---

# Second opinion

Ask another agent, one that hasn't seen this conversation, for an independent
take, so the user hears more than your own view. Use [agy.md](agy.md) by
default (a different model), [claude.md](claude.md) when the user asks for
Claude, or both when they ask for both.

Give it the context it needs, but keep the brief neutral: don't share your
own leaning or the user's, or it will tend to agree. Then relay its answer,
and say where you agree and where you don't.
