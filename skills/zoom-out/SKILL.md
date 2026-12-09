---
name: zoom-out
description: Step back from a project that has grown by patches, find what the user really wants, question the big decisions, cut it down hard, and prove the result. Works for code, docs, decks, research, or plans. Use when the user runs /zoom-out or asks to zoom out, step back, or rethink the whole thing.
disable-model-invocation: true
---

# Zoom out

Projects built with AI grow one reasonable step at a time: ask for a thing, it
gets added, something breaks, a patch goes on top. Nobody zooms out, and after
a while the core abstractions and data objects no longer fit what's needed.
Assume that has happened here until you've checked. The goal is a project
that is simpler, more real, more correct, and closer to what the user wanted,
so they look at it and think "I get it, this is so much simpler", and at
least once "I didn't think of that". Prove that rather than claiming it.

These are pointers to a way of thinking, not a checklist. Use judgment.

## Understand the intent

Read the user's raw prompts and full transcripts for this project, not
summaries. Claude Code keeps them in `~/.claude/projects/`, one folder per
working directory (worktrees get their own). Newer prompts count more. Old
ones are context, not orders. Most of what anyone says is noise: "like maybe
X" points at a vibe, not a spec. Find the 10% that matters, and write the
real intent down in a few sentences, in the user's words. If what they
literally asked for works against it, or the goal itself looks wrong, say so.

## Question everything

Think like the best person in the world at this kind of problem, working from
first principles. Research what exists and how the best teams do it, and
treat most of it as unproven until it holds up. Write out about 10
increasingly bold ways to solve it, from the safe one to the crazy one. The
best is often the one that makes most of the work disappear: reuse what
exists, one model call instead of a system, perfect one small slice before
scaling. When something is broken, look one level up: the cause is usually
the structure or the instructions, not the thing that broke.

## Cut

Aim for 2-4x smaller that works as well or better. For each cache, fallback,
flag, second way of doing the same thing, generic layer, special case,
section, slide, or rule, ask what breaks if it's deleted. Try it and see.
Keeping something needs a reason; removing it doesn't. One fact in one
place. Simpler means easier to understand, not just shorter, so don't move
the complexity somewhere else. In a rewrite, pin current behavior with a few
tests first, and fix the bugs you find separately afterward.

## Prove it

Start with the obvious checks, because they catch lies: totals add up, the
perfect input works, garbage fails. Read full outputs and traces, not scores.
Sample real results and look at each one. Use the thing end to end as a new
user would, or send a fresh agent (`second-opinion`). Say what's proven and
what's guessed, and count instead of saying "always".

## Report first

One line summing it up, then numbered items the user can answer by number:

1. The real intent, in their words.
2. The top 5 big decisions to question, ranked.
3. Gaps: what's missing, what we think we have but don't, what should be good
   but isn't, and blind spots.
4. 5 bold options, and which you'd pick and why.
5. The cut plan, with before and after numbers.
6. Checks run, proven vs guessed.
7. Every question, in one batch.

End with "Or should I just go ahead and fix everything?" Keep working on
whatever doesn't depend on the answers. Ask before anything risky or
external. If they say go, use your judgment and hand the result to
`to-ready` or `ready`.
