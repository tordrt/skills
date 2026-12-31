---
name: land
description: Rebase the current branch onto main (or another base branch), tidy its history, and fast-forward the base to it. Use when the user asks to land, ship, or fast-forward main.
---

# Land

There are no pull requests: a branch is rebased onto the base, reviewed, and
lands when the base fast-forwards to it, so its commits land as they are.
Never create a merge commit, rewrite `<base>`, or force-push `<base>`.

## Base branch

`<base>` is the branch named by `--base <branch>` or by plain words like "land
onto `dev`"; otherwise the remote's default branch
(`git symbolic-ref --short refs/remotes/origin/HEAD`), or else `main` or
`master`. If it doesn't exist locally, ask. `<upstream>` is
`<base>@{upstream}` (such as `origin/main`); with none, skip the remote steps.
Other skills take the same flag and pass it on.

If `<base>` is checked out in another worktree (`git worktree list`), move it
there with `git -C <path> merge --ff-only <ref>`, and only if that worktree is
clean; if it's dirty, ask. Ignore `(bare)` entries from `git worktree list` —
they are not worktrees, so never run `git status` or `merge` in them.
Otherwise use `git fetch <remote> <remote-base>:<base>` or
`git fetch . HEAD:<base>`. Never move `<base>` with `branch -f`, `update-ref`
or `reset`. Before passing `<base>` or `<upstream>` to `rev-parse` /
`merge-base`, verify the ref exists (`git show-ref --verify --quiet
refs/heads/<base>` or `refs/remotes/<remote>/<remote-base>`).

## Checks for both ready and land

Choose once from the whole branch diff against its merge base. Review depth
is separate from what needs testing.

- **Only docs, comments or agent instructions** (including `SKILL.md`):
  read the diff, run `git diff --check <base>...HEAD` and check what changed,
  such as links, examples or how the instructions handle a typical case.
  Skip the full suite. Executable Markdown follows the code rule below.
- **Code, builds, dependencies or other runtime changes** (even mixed with
  docs): run the repo's full check once. Count the same checks already run
  by the repo's `verify` skill or during development.

Reuse a known pass from the session or hand-off. Record the command, result
and commit ID. A clean rebase, a history tidy or a moving base doesn't
invalidate it. Use the branch diff and `git range-diff` to confirm the same
work carried over, even when the commit ID changed.

After a pass, check only the edits for a docs-only follow-up. For a
conflict that preserves behavior, inspect the resolution and run the
closest relevant tests. Repeat the full check only if the branch adds or
changes code, builds or dependencies, or resolving a conflict changes
behavior. Fix failed checks before landing.

## Steps

1. **Check.** Commit uncommitted changes that belong to this work, and ask if
   unsure. Stop if `HEAD` is `<base>`. If the branch has its own upstream,
   record its SHA before fetching, as the lease for step 5.
2. **Sync the base.** Fetch, and fast-forward `<base>` to `<upstream>` if it's
   behind. If they have diverged, stop and ask.
3. **Rebase** onto `<base>`. Resolve conflicts by the branch's intent and the
   base's newer code; ask when a conflict is a product or design question.
   Check with `git range-diff` that nothing intended was lost or reintroduced.
4. **Tidy.** Keep one commit per coherent change. Fold fixes into the
   commit they fix with `--fixup` and
   `git rebase --autosquash`. Don't squash unrelated changes together.
   Messages follow the repo's conventions. The subject says why the change
   matters, not how ("cut websocket frames by 70%", not "negotiate
   permessage-deflate"), and the body opens with the user's problem rather
   than a list of edits. Keep the harness's co-author trailer, and check for
   secrets.
5. **Apply the checks above.** Run only what's missing. If you ran a slow
   check and are landing, sync and rebase once more (steps 2–3). Carry the
   result forward and apply the conflict rule above if needed.

   If the branch has its own upstream, push it with
   `--force-with-lease=<branch>:<sha>`, never plain `--force`. The SHA is the
   one from step 1, or from your own last push. If the lease fails, fetch and
   reassess.

Stop here unless the user asked to land, and report the branch is ready.

6. **Push** `<base>` right away, before moving it locally, so a rejection
   leaves nothing to undo (skip it if there's no upstream or the user said not
   to). If CI already shows `<base>` failing, stop and tell the user, unless
   this work repairs it. Confirm `<upstream>` is an ancestor of `HEAD`, then
   `git push <remote> HEAD:<remote-base>`. If rejected because the base moved,
   repeat steps 2–3, apply the conflict rule above and retry immediately
   on a clean rebase.
7. **Fast-forward** `<base>` to `HEAD` as above. If that's refused before the
   push, retry as in step 6; after it, stop and ask.
8. **Leave post-landing checks to CI.** Don't wait or rerun checks locally,
   even if there's no CI. If you see a failure, report it immediately and
   propose a fix or revert. Land only the repair until the base passes.
9. **Report** the base, its new commit ID, the commits that landed, checks
   run or reused with results and their original commit IDs, and whether
   you pushed. Don't delete the branch or its worktree.
10. **Trash the workspace** if it landed and nothing is left for this session:
    run `komla trash` (or `baton` where `komla` isn't on PATH yet) as your very
    last command. Skip it if anything failed or waits on the user, if the user
    asked to keep the workspace, or outside Komla.
