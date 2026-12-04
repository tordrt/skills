---
name: before-after
description: Take before/after screenshots of a visual change, with the differences boxed, and nothing else. No review, rebase, or commits. Use when the user wants before and after shots while iterating on a change, or when another skill needs them.
---

# Before/after

Screenshot the change next to how it looked before, with the differences
boxed. This only takes pictures: don't review, commit, or change code unless
the user asks. Invoking it is permission to run the app and take screenshots.

- **After** is the working tree. **Before** is `<base>` (see `land`), or a ref
  the user names, such as `HEAD`; run it from a temporary
  `git worktree add --detach`, and remove that afterwards.
- Take each pair the way the repo already does, at the same viewport and
  state, with the page settled. Keep the shots outside the repo.
- Run `mark-diff.sh <before.png> <after.png> <out-dir>` from this skill's
  directory (needs ImageMagick 7), with a `SHOT_NAME` saying what the shot is.
  It boxes each change and copies a side-by-side into
  `/tmp/before-after/<branch>/`. Its header lists the tuning knobs.
- A difference the change didn't cause, such as rendering noise, means
  retaking the pair. After two retakes, raise `FUZZ` or mask the region, and
  say so.
- Report the path to each side-by-side and what each box shows.
