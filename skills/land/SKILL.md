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

## Steps

1. **Check.** Commit uncommitted changes that belong to this work, and ask if
   unsure. Stop if `HEAD` is `<base>`. If the branch has its own upstream,
   record its SHA before fetching, as the lease for step 5.
2. **Sync the base.** Fetch, and fast-forward `<base>` to `<upstream>` if it's
   behind. If they have diverged, stop and ask.
3. **Rebase** onto `<base>`. Resolve conflicts by the branch's intent and the
   base's newer code; ask when a conflict is a product or design question.
   Check with `git range-diff` that nothing intended was lost or reintroduced.
4. **Tidy.** One commit per coherent change, each passing the quick checks
   when practical. Fold fixes into the commit they fix with `--fixup` and
   `git rebase --autosquash`. Don't squash unrelated changes together.
   Messages follow the repo's conventions. The subject says why the change
   matters, not how ("cut websocket frames by 70%", not "negotiate
   permessage-deflate"), and the body opens with the user's problem rather
   than a list of edits. Keep the harness's co-author trailer, and check for
   secrets.
5. **Recheck.** The full check (what CI runs, and the repo's `verify`) has to
   pass once on this work, before or after the rebase. A pass during `ready`
   counts if you know the SHA it ran on. Don't repeat it because the base
   moved: with many agents landing, the base moves again before it finishes,
   and nobody lands. Rebasing and tidying aren't new work, so this holds even
   if the repo says to run it before every commit or before landing.
   - **After a rebase,** run the quick checks: compile, lint and unit tests.
     If the base changed code this work touches or relies on, add the one to
     three slow tests closest to it.
   - **Run the full check again** only if the work itself changed since it
     passed: new code, or a conflict you resolved by changing how it behaves.
   - **If the full check takes under two minutes,** just run it instead.

   If the branch has its own upstream, push it with
   `--force-with-lease=<branch>:<sha>`, never plain `--force`. The SHA is the
   one from step 1, or from your own last push. If the lease fails, fetch and
   reassess.

Stop here unless the user asked to land, and report the branch is ready.

6. **Push** `<base>` first, so a rejection leaves nothing to undo (skip it if
   there's no upstream or the user said not to). Confirm `<upstream>` is an
   ancestor of `HEAD`, then `git push <remote> HEAD:<remote-base>`. If
   rejected because the base moved, repeat steps 2 and 3, compile, and push
   again right away. Run step 5's other checks first only if the new base
   commits touch the same files as this work, or there was a conflict.
7. **Fast-forward** `<base>` to `HEAD` as above. If that's refused before the
   push, retry as in step 6; after it, stop and ask.
8. **Report** the base, its new SHA, the commits that landed, the SHA the
   full check passed on, the checks run since and their results, and whether
   it was pushed. Don't delete the branch or its worktree.
9. **Trash the workspace** if it landed and nothing is left for this session:
   run `komla trash` (or `baton` where `komla` isn't on PATH yet) as your very
   last command. Skip it if anything failed or waits on the user, if the user
   asked to keep the workspace, or outside Komla.
