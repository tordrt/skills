---
name: to-ready
description: Build what you described, then run ready on it, so it comes back reviewed, rebased, and proven for you to verify and land.
disable-model-invocation: false
---

# To ready

The user described a feature or a problem alongside this skill. Build it on a
task branch, then hand the branch to `ready`.

Pass any base branch the request names (`--base <branch>`) on to `ready`.

Invoking this skill is permission to run the app, drive a browser, and take
screenshots or recordings for proof.

## Steps

1. **Understand it.** For a bug, reproduce it first. For a visual change, take
   the before shots now if the repo's `verify` skill has a command for them.
2. **Implement** the request on a task branch, and commit it. Before writing
   code, use `software-design` if the change adds or reshapes a module,
   interface, or data model. Ask only if the request is ambiguous in a way
   that changes the result.
3. **Verify as you go**, with the repo's `verify` skill if it has one: run the
   real thing, look at it, try the edge cases, and fix what you find before
   moving on. For docs or instructions alone, check the edits directly.
   Leave any full check to `ready` after review. Pass along commands, results
   and commit IDs so it can reuse them.
4. **Run `ready`** on the branch. Its hand-off is this skill's hand-off. The
   user verifies the branch and lands it.
