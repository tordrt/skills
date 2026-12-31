---
name: ready
description: Get the current branch ready to land, without landing it. Reviews with /code-review at a depth matched to the change's risk, fixes what the branch got wrong, rebases and tidies, and checks what changed, with before/after shots for visual changes. Use when the user asks to get a branch ready, or when another skill hands off to it.
---

# Ready

Take the current branch to reviewed, rebased, tidy, and proven, then hand it
to the user, who verifies and lands it. Only the user moves `<base>` to the
branch.

It's ready when every review finding is fixed, reported as pre-existing, or
declined; the branch is rebased and tidy; and the checks for this change
and the proof have passed. Rebase once, in step 4. If `<base>` moves after that,
leave it: `land` rebases again. The steps below are the usual way there.

`<base>` is chosen as `land` describes. Pass it on to `land`.

Invoking this skill is permission to run the app, drive a browser, and take
screenshots for proof.

## Steps

1. **Scope.** Work on a task branch, with this work committed. Review
   everything since the merge base with `<base>`.
2. **Pick the depth**, unless the user named one. Always name the level,
   because `/code-review` with no level reuses the last one typed.
   - `low`: only prose that nothing runs or follows as instructions, such as
     docs, copy, or comments.
   - `high`, plus one `/security-review`: anything that touches a trust
     boundary, such as auth, secrets, or a network or IPC surface.
   - `medium`: everything else.

   A repo's `REVIEW.md` may say which paths get which level.
3. **Review** with `/code-review <level> <target>`. Sort each finding, from
   either review, into one of:
   - **Fix:** this branch caused it, and it should be fixed before this
     ships. Commit as `--fixup`, so `land` folds it into the commit it fixes.
   - **Pre-existing:** the same behavior is on `<base>`. Report it; don't fix
     it here.
   - **Decline:** say why in one line.

   Review again only if a fix changed a design or code beyond the flagged
   lines, at most 3 rounds in total. A later round reviews only the fixup
   commits, not the whole branch again, and skips findings you already
   declined.
4. **Rebase, tidy and check** with `land` through step 5. Use its check
   rules, including the docs-only path. Note the review in the body of the
   commit it covers, such as `Reviewed with /code-review (medium): 2 rounds.`
5. **Prove it.** Count evidence from step 4. For docs or instructions alone,
   show what you checked and go to hand-off. For behavior changes, fill
   any gaps with the nearest repo `verify` skill or the steps in its agent
   docs and scripts. Skip checks that already passed. Show the bug reproduced
   and then fixed, or a run where the change works. For a visual change,
   also take before/after shots against `<base>`, with the repo's own
   command or else `before-after`.

   If the repo has no `verify` skill, work out how to verify it, and propose
   one in the hand-off with what you learned. Don't add it to this branch.

   If the proof fails, or the diff shows a change the branch made that it
   shouldn't have, fix it and repeat from step 4, at most twice. If it still
   fails, hand off anyway and say exactly what fails. A difference the branch
   didn't cause, such as rendering noise, means retaking the pair,
   not changing code.
6. **Hand off.** Report the branch and its commits, the review level and
   rounds, what review fixed, what was pre-existing and what you declined, the
   checks run or reused (command, result and original commit ID), what you
   verified and how, any new side-by-side paths and what changed in each,
   and how to run it. Say "land it" fast-forwards `<base>` when the user
   is happy.
