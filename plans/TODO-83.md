# TODO-83: check for conflicts with the default branch before opening or updating a PR

## Summary

A PR that conflicts with the default branch gets no CI: Azure DevOps queues no build for it, and GitHub
does not run `pull_request` workflows. In a client project's feature, 5 of 6 PRs conflicted when they were
opened, and waited hours before anyone noticed.

Before pushing a branch for a PR, the factory checks it against the latest default branch. If it
conflicts, the factory merges the default branch in, resolves the conflicts and runs the tests again.
If it does not, nothing changes: no merge, and no extra test run.

This is the first of three stories split from the original TODO-71:

- **TODO-83**: a PR does not conflict when it is opened or updated (this one).
- **TODO-71**: a PR that starts to conflict while in review is unblocked by the loop.
- **TODO-84**: failing CI counts as review feedback.

## Context

- `implement-next` step 2 pulls the default branch when the iteration starts, and step 4 branches from it.
  Implementing, reviewing and testing can take hours, and step 9 then pushes without looking at the
  default branch again.
- `implement-alternatives` step 3 has the same gap for each alternative, and a longer wait, since it
  builds them one after another.
- `revise-story` step 2 merges the default branch when a branch conflicts, but only at the start. The
  revision itself can take long enough for a new conflict.
- TODO-67 settled that the default branch is merged into a story's branch **only when it conflicts**,
  because each push re-runs CI. This story keeps that rule.

No `Depends on` line: this story builds on nothing unmerged. For its overlap with TODO-76, see Risks.

## Choices

**Chosen: check after the commit and before the push, and act only on a conflict.**

| Alternative | Why not |
|---|---|
| Merge the default branch before the full test run, always | Every PR would carry a merge commit it doesn't need. Testing against the latest default branch is the merge queue's job (TODO-67). |
| Check before the full tests, while the change is uncommitted | It would save the second test run, but git refuses to merge over uncommitted changes to the same files. Working around that means committing earlier or stashing. |
| Rebase | Simpler history on a new branch, but `revise-story` must merge, since the reviewer has seen its commits. One rule for all callers is simpler. |
| Leave it to TODO-71 | The conflict would wait for a later iteration, and the PR would open without CI. |

## Design

A new paragraph in `implement-next` step 9, before **Feature-branch mode**, titled **Check for
conflicts**. It says:

1. It applies before every push of a branch that has, or is about to get, a PR. Direct mode skips it.
2. `git fetch origin`, then `git merge-tree --write-tree origin/<default> HEAD`. This changes neither the
   checkout nor the branch.
   - Exit code 0: no conflict. Push.
   - Exit code 1 **with a tree id as the first line of output**: conflict. Continue below.
   - Anything else is an error, not a conflict. Git also exits with 1 when a ref does not exist, but then
     prints no tree id. Git older than 2.38 lacks `--write-tree`: there, try
     `git merge --no-commit --no-ff` and abort it when it is clean.
3. **For a story built on another story's branch**, merge the latest of that branch first if it has moved,
   and check again: the other story may have resolved the same conflict already. If that branch still
   conflicts with the default branch itself, leave those conflicts to its story. Push, and say so in the
   PR description.
4. Merge with `git merge --no-commit origin/<default>`. Resolve each conflict so that both changes keep
   their intent. Read what the other side was for (its commits, its `plans/<KEY>.md`) rather than picking
   a side.
5. Run the full tests again. The rules of *Run the full tests* for a fix the review passes did not see
   apply: a resolution that changes reviewed behaviour or design gets another pass if any are left, and
   otherwise a line in the PR description. That pass reviews the diff against `origin/<default>`.
6. Commit the merge on its own, with the files that conflicted in its message, and push. Nothing but the
   resolution goes into the merge commit.
7. Check once. If the default branch moves again during the tests, push anyway. Otherwise a busy default
   branch could keep the iteration going forever.

If the conflict cannot be resolved, because the two changes contradict each other or the tests cannot be
made to pass, run `git merge --abort` and follow step 9's **Blocked**. The note names the conflicting files
and the change on the other side.

## Files to Change

- **`skills/implement-next/SKILL.md`**
  - Step 9: the paragraph above. *Feature-branch mode* item 1 becomes "Check for conflicts (above), then
    push the feature branch".
  - Step 9's **Blocked**: add an unresolvable conflict to its list of causes.
  - Step 8, *Run the full tests*: "it is the iteration's only full run" is no longer always true. Add the
    exception.
- **`skills/implement-alternatives/SKILL.md`** step 3, item 3: check for conflicts before pushing, as
  `implement-next` step 9 describes. An alternative whose conflict cannot be resolved is treated as one
  that cannot be completed.
- **`skills/revise-story/SKILL.md`**
  - Step 2: detect and resolve a conflict the way *Check for conflicts* describes, replacing the
    `git merge-tree` command given there. Keep the merge at the start, since the fixes are written on
    top of it.
  - Step 4, item 1: check again before pushing.
- **`docs/ARCHITECTURE.md`**: one sentence in the `implement-next` description, and one in the
  `revise-story` paragraph.
- **`README.md`**: no change. The workflow a person sees is the same.

Not changed: `fix-pipelines`. It branches from a freshly pulled default branch for one small fix at a
time, so the gap is short.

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

To land a commit mid-run, have a test script in the scratch repository push it from a second clone.

Then read the three changed skills end to end, as `CLAUDE.md` asks.

## Risks / Edge Cases

- **A wrong resolution can silently undo somebody's work.** Reading the other change's intent, the full
  tests and the separate merge commit are the safeguards. The separate commit lets a reviewer look at
  the resolution alone.
- **Overlap with TODO-76** (approved, not implemented), which moves borrowed steps to `skills/shared/`. This
  story adds one more: `revise-story` and `implement-alternatives` both borrow *Check for conflicts*.
  Either can land first:
  - TODO-83 first: TODO-76 must also move this paragraph. Add it to that plan's table of borrowed steps
    as part of this story.
  - TODO-76 first: put the paragraph in a shared file of its own, `skills/shared/check-conflicts.md`. It
    commits, so it cannot go into `build-change.md`.
- **TODO-80 and TODO-81** change the review steps, not step 9. No conflict expected.
