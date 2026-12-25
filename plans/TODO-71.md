# TODO-71: unblock a story's PR that conflicts with the default branch

## Summary

A PR in review starts to conflict when something else is merged. It then gets no CI and cannot be merged,
and today the factory notices only if a person sends the story back or comments on it.

The loop finds such PRs and resolves their conflicts before it starts new work:

- **Always on.** It does not depend on `auto_revise_implementation`: resolving a conflict answers no review
  comment and needs no reviewer's judgement.
- **Only the conflict.** With that setting off, review comments on the PR stay untouched, and stay
  unaddressed.

This story also fixes a defect in `review-feedback` that these merges would trigger all the time: a merge
of the default branch makes earlier review comments look addressed.

**Depends on TODO-83**, which defines how a conflict is detected and resolved. TODO-84 (failing CI) builds on
this story.

## Context

- `work-next` row 1 takes stories sent back and, with `auto_revise_implementation: true`, stories in review
  with unaddressed feedback. Its *Adding a work type* puts unblocking a PR in band 2, "finish what is in
  flight", which is rows 1–2.
- `revise-story` already checks out a story's branches, merges the default branch into one that conflicts,
  pushes and returns the story to In Review.
- **The defect.** `review-feedback` counts feedback as unaddressed when it is newer than "the latest commit
  on the branch". A merge of the default branch is such a commit, and it answers nothing. Feedback left
  before it is lost. GitHub's "Update branch" button causes this today.
- **A second way to lose feedback.** Feedback also counts as addressed when it is older than the factory's
  last reply in the same PR or issue. A comment like "conflict resolved" would therefore hide every open
  comment on that PR.

**Depends on:** TODO-83

## Choices

**Where the work is done.** Chosen: `revise-story`, told to handle the conflict only.

| Alternative | Why not |
|---|---|
| A new `resolve-conflicts` skill | It would repeat `revise-story`'s claim, checkout, merge, push and hand-back, and leave out one step. |
| Treat a conflict as feedback in `review-feedback` | It would then follow `auto_revise_implementation`. A conflict also has no author, no time and no review round. |

**How a conflict is found.** Chosen: `git merge-tree` on the fetched branches, then one call to the host for
the branches that conflict. Asking the host about every PR costs a call per story per iteration, and
GitHub answers `UNKNOWN` until it has worked the result out.

**Setting.** None. A project that wants this off can say so in a `work-next` override.

## Design

### Finding candidates (`work-next`, row 1)

A third kind of candidate, **Conflicting**, whatever `auto_revise_implementation` says. For each story in
`tasks find implementation-review` that has feature branches in row 1's branch list:

1. Check each `origin/<branch>` against `origin/<default>` as `check-conflicts.md` (TODO-83) describes,
   without checking the branch out or merging. On Git older than 2.38, which lacks
   `git merge-tree --write-tree`, ask the host whether the PR conflicts instead of trying a merge: the
   checkout must not change here. An answer of "not known yet" counts as no conflict in this iteration.
2. For a branch that conflicts, check that it has an **open** PR against the default branch. This matters: a
   squash-merged branch that was not deleted also reports conflicts, and so does an alternative whose PR
   was closed.

A story with at least one such PR is a candidate, except when:

- `auto_revise_implementation` is on and the story has unaddressed feedback whose review round is still
  open. Once the round ends, one revision handles the feedback and the conflict in one push.
- **On the `todo` backend**, its last note is a `**Blocked**` one. `[>]` means both In Progress and In
  Review there, so a blocked story would otherwise be picked again in every iteration. On the other
  backends it is In Progress, and `find` does not return it.

The order within the row does not change: a story that others depend on goes first, then backlog order.

The row needs no limit. A story is a candidate only while it conflicts, so it gets at most one push for
each conflicting change to the default branch.

### Handing over

`work-next` claims the story like one in review with feedback: `view` it first, treat an assigned story or
one that left `In Review` as a lost race, then `claim implementation <key>`. It hands the story over
marked **conflict only**, unless `auto_revise_implementation` is on and the story has unaddressed feedback.
In that case it is a normal revision, which resolves the conflict too.

`implement-next` passes the mark on to `revise-story`, in its step 4. The mark is part of what `work-next`
hands over, so neither skill refers to the other's steps.

### Resolving it (`revise-story`, conflict only)

- Step 2: merge the default branch into each conflicting branch with an open PR. Do not gather feedback.
  "If you cannot tell why the story was sent back" does not apply.
- Step 3: skip it. Any further review follows `check-conflicts.md`.
- **Do not run the whole test suite.** Build, and run only the tests that cover the files that conflicted.
  The PR's CI runs the full suite on the push, which it could not do while the PR conflicted. A revision
  that also handles feedback still runs the full tests.
- Step 4: push the merge, post **no comment** on the PR or the issue, and return the story to `In Review`.
  The merge commit is the record. Leave the PR description alone, unless `check-conflicts.md` calls for a
  line in it.
- If the branch no longer conflicts once the story is claimed, or the push is rejected because a person
  resolved it meanwhile, discard the local merge and return the story to `In Review`.
- If the conflict cannot be resolved, abort the merge, push nothing for that branch, and leave the story In
  Progress with the `**Blocked**` note (`build-change.md`, *Hand back*).
- With several branches (alternatives), one that cannot be resolved does not stop the others: resolve and
  push those first. The story still stays In Progress, so the loop does not retry it in every iteration.
  The `**Blocked**` note also lists the PRs that are ready to review.
- `record-lessons.md` applies as usual: a merge that went as expected records nothing.

A story **a person sent back** whose only problem is a conflict also has a clear reason now: resolve it
instead of asking why it came back.

### The `review-feedback` fix

- **The last change to the work** leaves out merges. For a branch:
  `git log -1 --first-parent --no-merges --format=%cI origin/<default>..origin/<branch>`.
  `--no-merges` drops the merge commit. `--first-parent` drops the commits that came in with a merge of
  another story's branch.
- For an issue comment, take the latest such commit across the story's branches.
- **A `**Blocked**` note is not a reply.** It reports a state and answers no feedback.
- `revise-story` therefore commits fixes separately, never inside the merge commit. TODO-83 already
  requires that of the resolution.

## Files to Change

- **`skills/review-feedback/SKILL.md`**, *What counts*: the fix above, with its reason in one sentence. Do this
  first, in its own commit: it is correct without the rest.
- **`skills/work-next/SKILL.md`**
  - `description`: mention PRs that conflict.
  - Step 1: a **Shared files** paragraph for `check-conflicts.md`, in the wording the other skills use.
  - Step 3: the row 1 cell, the *Row 1* section, and row 4's "without the stories of row 1" (still
    correct; check it).
  - Step 4: the second bullet covers "a candidate in review with feedback **or a conflict**", and the
    conflict-only mark.
  - *Adding a work type*: "keeping PRs mergeable" is no longer a future row.
- **`skills/implement-next/SKILL.md`**: the `description`; step 3's paragraph on stories that arrive already in
  review; step 4 passes the mark on.
- **`skills/revise-story/SKILL.md`**: the `description`, the introduction ("was sent back" is no longer always
  true), and steps 2–4 as above.
- **`skills/shared/check-conflicts.md`**: `work-next` uses its check but not its merge. Say in the contract that
  the check alone changes nothing, and name `work-next` as a reader of it. Let the check take the branch to
  compare, `HEAD` by default, and say that a caller that must not change the checkout asks the host instead
  of using the trial merge for older Git. In its test step, make the
  exception for a conflict-only run: the build and the tests that cover the conflicting files, not the full
  suite.
- **`docs/ARCHITECTURE.md`**: the `revise-story`, `review-feedback` and *The loop* sections, including the table
  and "unblocking PRs" in *Adding a work type*.
- **`README.md`**: in *Workflow* item 5, say that the factory resolves conflicts on PRs in review by itself.
- **`skills/customize/SKILL.md`**: no change. It reads step titles from the skills and the shared files.

Not changed: `tasks`, the backend docs and the claim protocol. No new config setting.

## Verification

Use a scratch GitHub repository with the `todo` backend and `feature_branches: true`, running
`claude -p "/microfactory:work-next"`:

| Case | Expect |
|---|---|
| Setting off; a PR conflicts and has an unanswered comment | the conflict is resolved, nothing is posted, the story is In Review, and `review-feedback` still reports the comment as unaddressed |
| The same run's tests | the build and the tests for the conflicting files, not the full suite |
| Setting on; same PR, round over | one revision: the merge, the fix, the full tests, a reply, one push |
| Setting on; round still open | skipped; the next row is taken |
| A PR in review with no conflict | not a candidate |
| A squash-merged PR whose branch was not deleted | not a candidate |
| `make-alternatives` story: one PR closed, one conflicting | only the open one is updated |
| `make-alternatives` story: two PRs conflict, one cannot be resolved | the other is pushed; the story stays In Progress with a `**Blocked**` note that lists the PRs ready to review |
| `work-next` looks for conflicting PRs | the checkout and its current branch do not change |
| A conflict that cannot be resolved | a `**Blocked**` note; the next iteration does not pick the story again |
| "Update branch" pressed on GitHub after a comment | the comment still counts as unaddressed |

Test the claim path (assign, verify, transition) with one GitHub Issues story, since `todo` has no
assignees. Azure Repos needs a client project; report it as not verified if none is available.

Then read each changed file end to end.

## Risks / Edge Cases

- **Changed behaviour on upgrade.** Projects with `auto_revise_implementation` off will see the factory push
  merge commits to PRs in review. Say so in the release notes.
- **A merge can break something outside the conflicting files.** A conflict-only run does not see it; the
  PR's CI does. In a project whose PRs have no CI, nothing runs the full suite before the merge.
- **Approvals may be dismissed** where the host does that on a push. The PR could not be merged anyway.
- **Every merge can make other PRs conflict again.** With many open PRs this costs iterations and CI runs.
  `max_in_review` bounds it. Resolving only real conflicts keeps it as low as it can be.
- **A person working on the same branch.** The push is never forced. A rejected push is handled as above.
- **"Update with rebase" on GitHub** rewrites commit dates, so earlier comments still look addressed after
  it. This is a known limit, and not caused by this story.
- **Not included: stacked branches.** Bringing a branch up to date after the PR below it merges belongs with
  TODO-54. Such a branch is handled here only when it conflicts with the default branch.
