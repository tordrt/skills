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
5. **Check only what needs it.** The full check (what CI runs, and the repo's
   `verify`) has to pass once on this work, before or after the rebase. A pass
   during `ready` counts if you know the SHA it ran on. If there isn't one,
   run it now and, if you're landing, repeat steps 2 and 3 after it. Run it
   again only if the work itself changed since: new code, or a conflict you
   resolved by changing how it behaves.

   A rebase or tidy alone calls for no checks, even if the repo says to run
   them before every commit or before landing: with many agents landing, the
   base moves again before they finish, and nobody lands. Compile and run the
   one to three tests closest to the overlap only if:
   - the rebase had a conflict;
   - the new base commits touch the same files as this work, or code it
     directly relies on; or
   - both sides changed migrations, lockfiles or generated code.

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
   repeat steps 2 and 3 and push again. Judge step 5's list on only the base
   commits that are new since the last attempt.
7. **Fast-forward** `<base>` to `HEAD` as above. If that's refused before the
   push, retry as in step 6; after it, stop and ask.
8. **Check the base after landing.** Two changes that each pass alone can
   break together, and this is where that shows. If CI runs the full check on
   `<base>`, leave it to CI and don't wait. Otherwise, if `HEAD` isn't the SHA
   the full check passed on, run it now on the landed commit. If it fails,
   tell the user at once, with the failure and the likely cause, and propose a
   fix or a revert. Land nothing but the repair until the base passes.
9. **Report** the base, its new SHA, the commits that landed, the SHA the
   full check passed on, any checks run since and their results, who checks
   the base now, and whether it was pushed. Don't delete the branch or its
   worktree.
10. **Trash the workspace** if it landed and nothing is left for this session:
    run `komla trash` (or `baton` where `komla` isn't on PATH yet) as your very
    last command. Skip it if anything failed or waits on the user, if the user
    asked to keep the workspace, or outside Komla.
