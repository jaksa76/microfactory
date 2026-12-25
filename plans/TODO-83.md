# TODO-83: keep a story's PR moving: fix conflicts and failing CI

## Summary

A PR that conflicts with the default branch gets no CI and cannot be merged. In a client project's feature,
5 of 6 PRs conflicted when they were opened, and waited hours before anyone noticed. A PR whose CI fails
waits in the same way.

The factory fixes both by itself: conflicts before it pushes, and either problem while the PR is in review.

This story replaces TODO-71 and TODO-84, which were split from it and then merged back.

## Choices

**Chosen: say what to achieve and when to stop, and leave the how to the agent.** It knows how to detect a
conflict, read a CI log and recognise a flaky test. The skills state only what it cannot work out alone:
when to look, when to stop, and what other sessions rely on.

| Alternative | Why not |
|---|---|
| Spell out the commands, causes, retries and time limits (the earlier plans, in git history) | A shared file, commit trailers, special modes and per-host tables, mostly for cases nobody has seen. Add a rule when a real run shows it is needed. |
| Follow `auto_revise_implementation` | That setting is about answering reviewers. Unblocking a PR answers no one, so it is always on. |

## Design

The wording below is close to what the skills should say. Keep it this short.

**`implement-next` and `revise-story`, before pushing a branch that has or gets a PR:**

> If the branch conflicts with the latest default branch, merge it in, resolve the conflicts so that both
> changes keep their intent, and re-run the tests. Without a conflict, do not merge.

`implement-alternatives` does not do this: most of its PRs are closed without merging. A later iteration
picks up the ones that conflict.

**`work-next`, row 1, whatever `auto_revise_implementation` says:**

> *Stuck:* a story in review with an open PR that cannot move forward, because it conflicts with the default
> branch or its CI fails (and does not fail the same way on the default branch). Look without changing the
> checkout. Leave an alternative alone when another one of its story is already merged.

It is claimed like a story in review with feedback. The hand-over says that the PR is stuck, and whether there
is feedback to address too.

**`revise-story`, for a stuck PR:**

> Fix what blocks the PR, and push. Never weaken a check to make it pass. For a conflict alone, run only the
> tests the conflict affects: the PR's CI runs the full suite. Leave review comments alone, without replying,
> and mark every commit but a merge with an `Unblocks-PR` trailer, unless you were also handed feedback to address. If the branch's history or the PR's
> earlier CI runs show that an attempt at the same problem already failed, or you cannot fix it, leave the story In Progress with the `**Blocked**` note.

- With several alternatives, fix the ones that can be fixed before blocking the story.
- A conflict's resolution is not reviewed. The tests check it, and the PR description names the files.

**The `todo` backend** has one checkbox for In Progress and In Review, so a blocked story looks like one in
review. `backends/todo.md` settles it, and the skills stay backend-agnostic: an item with a `**Blocked**` note
and no later `**Back in review**` one is not eligible for implementation review, and the transition to In Review adds
that second note. A story's own status and notes are committed on the default branch, where sessions read them.

**`review-feedback`, *What counts*.** This one stays precise, because it is an existing bug that loses comments.
"The last change to the work" is the latest commit on the branch, and a merge of the default branch is such a
commit. It makes earlier comments look addressed, although it answers nothing. GitHub's "Update branch"
button causes this today.

- Leave merges out:
  `git log -1 --first-parent --no-merges --format=%cI origin/<default>..origin/<branch>`.
- Leave out commits with an `Unblocks-PR` trailer too (`--invert-grep --grep='^Unblocks-PR:'`): a fix for CI
  alone would hide the open comments in the same way.
- A `**Blocked**` note is not a reply to feedback.
- So `revise-story` never puts a fix inside a merge commit.

## Files to Change

- **`skills/review-feedback/SKILL.md`**: *What counts*. Do this first, in its own commit: it is correct without the
  rest.
- **`skills/implement-next/SKILL.md`**: step 7, *Feature-branch mode* item 1; step 3's paragraph on stories that
  arrive already in review; step 4 passes on that the PR is stuck; the `description` if it no longer fits.
- **`skills/revise-story/SKILL.md`**: the `description` and introduction ("was sent back" is no longer always true),
  and steps 2–4.
- **`skills/work-next/SKILL.md`**: the `description`, the row 1 cell and section, step 4, and *Adding a work type*
  ("keeping PRs mergeable" is no longer a future row).
- **`skills/shared/build-change.md`**, *Run the full tests*: "it is the iteration's only full run" is no longer
  always true.
- **`skills/tasks/backends/todo.md`**: blocked items, as above.
- **`docs/ARCHITECTURE.md`**: the `revise-story`, `review-feedback` and *The loop* sections.
- **`skills/init-factory/SKILL.md`**: the question about `auto_revise_implementation` says that stuck PRs are fixed either
  way.
- **`README.md`**: *Workflow* item 5: the factory fixes conflicts and failing CI on PRs in review by itself.

Not changed: `tasks` and the other backend docs, the claim protocol, `implement-alternatives`, `fix-pipelines`. No new
config setting and no new shared file.

## Verification

Use a scratch GitHub repository with the `todo` backend, `feature_branches: true` and a workflow on
`pull_request`:

| Case | Expect |
|---|---|
| The default branch moves during the implementation, without a conflict | no merge commit |
| It moves with a conflict | the conflict is resolved before the push; the PR is mergeable and its workflow runs |
| `auto_revise_implementation` off; a PR in review conflicts and has an unanswered comment | the conflict is resolved, nothing is posted, and `review-feedback` still reports the comment |
| CI fails on a PR in review because of the change | it is fixed without weakening the check |
| The same PR also has an unanswered comment, setting off | `review-feedback` still reports the comment after the fix |
| CI fails the same way on the default branch | the story is left alone |
| A problem that cannot be fixed | a `**Blocked**` note; the next iteration does not pick the story again |
| "Update branch" pressed on GitHub after a comment | the comment still counts as unaddressed |

Test the claim path with one GitHub Issues story, since `todo` has no assignees. Report Azure Repos as not
verified if no project is available. Then read each changed file end to end.

## Risks / Edge Cases

- **Less predictable behaviour.** An agent may re-run a check or run more tests than needed. That is
  accepted. Add a rule when it causes a real problem.
- **A wrong resolution can silently undo somebody's work.** The tests, CI and the separate merge commit are the
  safeguards.
- **A merge can break something outside the conflicting files.** Only the PR's CI catches it. A project whose
  PRs have no CI gets no full run there.
- **Changed behaviour on upgrade.** Projects with `auto_revise_implementation` off will see the factory push to PRs
  in review. Say so in the release notes.
- **Overlap with TODO-80, TODO-81 and TODO-85.** They change some of the same skills, in other places.
