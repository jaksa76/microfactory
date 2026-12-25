# TODO-83: check for conflicts with the default branch before opening or updating a PR

## Summary

A PR that conflicts with the default branch gets no CI: Azure DevOps queues no build for it, and GitHub
does not run `pull_request` workflows. In a client project's feature, 5 of 6 PRs conflicted when they were
opened, and waited hours before anyone noticed.

Before `implement-next` or `revise-story` pushes a branch for a PR, it checks it against the latest default branch. If it
conflicts, the skill merges the default branch in, resolves the conflicts and runs the tests again.
If it does not, nothing changes: no merge, and no extra test run.

This is the first of three stories split from the original TODO-71:

- **TODO-83**: a PR does not conflict when it is opened or updated (this one).
- **TODO-71**: a PR that starts to conflict while in review is unblocked by the loop.
- **TODO-84**: failing CI counts as review feedback.

## Context

- `implement-next` step 2 pulls the default branch when the iteration starts, and step 4 branches from it.
  Building the change (step 6) can take hours, and step 7 then pushes without looking at the
  default branch again.
- `implement-alternatives` step 3 has the same gap, but stays as it is (see *Files to Change*).
- `revise-story` step 2 merges the default branch when a branch conflicts, but only at the start. The
  revision itself can take long enough for a new conflict.
- TODO-67 settled that the default branch is merged into a story's branch **only when it conflicts**,
  because each push re-runs CI. This story keeps that rule.

- Since TODO-76, a skill never refers to another skill's steps. Steps several skills follow are files in
  `skills/shared/`, each opening with its contract. Every skill that follows one names it in its **Shared
  files** paragraph.

No `Depends on` line: this story builds on nothing unmerged.

## Choices

**Chosen: check after the commit and before the push, and act only on a conflict.**

| Alternative | Why not |
|---|---|
| Merge the default branch before the full test run, always | Every PR would carry a merge commit it doesn't need. Testing against the latest default branch is the merge queue's job (TODO-67). |
| Check before the full tests, while the change is uncommitted | It would save the second test run, but git refuses to merge over uncommitted changes to the same files. Working around that means committing earlier or stashing. |
| Rebase | Simpler history on a new branch, but `revise-story` must merge, since the reviewer has seen its commits. One rule for all callers is simpler. |
| Leave it to TODO-71 | The conflict would wait for a later iteration, and the PR would open without CI. |

## Design

A new shared file, `skills/shared/check-conflicts.md`, because two skills need it, and
TODO-71 adds a third. It is separate from
`build-change.md`, which never commits. Its contract:

- **You need:** a story's branch with everything committed, and the review passes left.
- **You hand back:** a branch that can be pushed, with a merge commit when it had conflicts, or what blocks it.
- **Never here:** push, claim, or change the story's status.
- **Overrides:** `implement-next`'s apply; the calling skill's own win.
- Followed by `implement-next` and `revise-story`.

Its one step, *Check for conflicts*, says:

1. The calling skill follows it before it pushes a branch that has, or is about to get, a PR. Direct mode
   skips it.
2. `git fetch origin`, then `git merge-tree --write-tree origin/<default> HEAD`. This changes neither the
   checkout nor the branch.
   - Exit code 0: no conflict. Done.
   - Exit code 1 **with a tree id as the first line of output**: conflict. Continue below.
   - Anything else is an error, not a conflict. Git also exits with 1 when a ref does not exist, but then
     prints no tree id. Git older than 2.38 lacks `--write-tree`: there, try
     `git merge --no-commit --no-ff` and abort it when it is clean.
3. **For a story built on another story's branch**, merge the latest of that branch first if it has moved,
   and check again: the other story may have resolved the same conflict already. If that branch still
   conflicts with the default branch itself, leave those conflicts to its story. Hand the branch back as it
   is, and have the PR description say so.
4. Merge with `git merge --no-commit origin/<default>`. Resolve each conflict so that both changes keep
   their intent. Read what the other side was for (its commits, its `plans/<KEY>.md`) rather than picking
   a side.
5. Run the full tests again. The rules of `build-change.md`'s *Run the full tests* for a fix the review passes did not see
   apply: a resolution that changes reviewed behaviour or design gets another pass if any are left, and
   otherwise a line in the PR description. That pass reviews the diff against `origin/<default>`.
6. Commit the merge on its own, with the files that conflicted in its message. Nothing but the
   resolution goes into the merge commit.
7. Check once. If the default branch moves again during the tests, go on anyway. Otherwise a busy default
   branch could keep the iteration going forever.

If the conflict cannot be resolved, because the two changes contradict each other or the tests cannot be
made to pass, run `git merge --abort` and hand that back as what blocks the story:
the calling skill posts the `**Blocked**` note (`build-change.md`, *Hand back*). The note names the conflicting files
and the change on the other side.

## Files to Change

- **`skills/shared/check-conflicts.md`**: new, as above.
- **`skills/shared/build-change.md`**
  - *Run the full tests*: "it is the iteration's only full run" is no longer always true. Add the
    exception.
  - *Hand back*, **Blocked**: add an unresolvable conflict to what blocks a change.
- **`skills/implement-next/SKILL.md`**
  - **Shared files**: add `check-conflicts.md`.
  - Step 7, *Feature-branch mode* item 1: follow `check-conflicts.md`, then push the feature branch.
- **`skills/revise-story/SKILL.md`**
  - **Shared files** and the sentence on whose overrides apply: add `check-conflicts.md`.
  - Step 2: follow it, replacing the `git merge-tree` command given there. Keep the merge at the start, since
    the fixes are written on top of it.
  - Step 4, item 1: follow it again after the commit and before the push.
- **`skills/customize/SKILL.md`**, *Shared steps*: add the file to those `implement-next`'s overrides apply to.
- **`CLAUDE.md`** and **`docs/ARCHITECTURE.md`**: the file in the `shared/` layout.
- **`docs/ARCHITECTURE.md`**: also the list of files `implement-next`'s overrides apply to, one sentence in the
  `implement-next` description, and one in the `revise-story` paragraph.
- **`README.md`**: no change. The workflow a person sees is the same.

Not changed:

- `implement-alternatives`. Most of its PRs are closed without merging, so resolving their conflicts before
  the push is mostly wasted work. An alternative that conflicts opens without CI, and a later iteration
  resolves it (TODO-71).
- `fix-pipelines`. It branches from a freshly pulled default branch for one small fix at a time, so the gap
  is short.

## Verification

There is no automated suite. Use a scratch GitHub repository with the `todo` backend,
`feature_branches: true` and a workflow on `pull_request`:

| Case | Expect |
|---|---|
| The default branch does not move | no merge commit; the full tests run once |
| It moves without a conflict | the same |
| A conflicting commit lands during the implementation | one merge commit with only the resolution, a second full test run, and a PR that shows as mergeable with its workflow running |
| A conflict where the two changes contradict each other | a `**Blocked**` note, no PR, the branch pushed without a half-finished merge |
| `feature_branches: false` | no check |
| A `make-alternatives` story | no check; the PRs open even when they conflict |

To land a commit mid-run, have a test script in the scratch repository push it from a second clone.

Then read the changed skills and shared files end to end, as `CLAUDE.md` asks.

## Risks / Edge Cases

- **A wrong resolution can silently undo somebody's work.** Reading the other change's intent, the full
  tests and the separate merge commit are the safeguards. The separate commit lets a reviewer look at
  the resolution alone.
- **Overlap with TODO-80 and TODO-81.** They change `build-change.md` too, but its review steps, and this
  story changes one sentence in *Run the full tests* and one in *Hand back*. Either can land first.
