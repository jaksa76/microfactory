---
name: revise-story
description: Revise a story whose implementation was sent back — a reviewer rejected or commented on its PR and a human moved the story back to Plan Approved, or, with auto_revise_implementation on, work-next found unaddressed review feedback on a story still In Review. Finds the story's existing feature branches and PRs, gathers the unaddressed review feedback, fixes the existing implementation, pushes, replies to the feedback and returns the story to In Review. Loaded by implement-next when the claimed story already has a branch or PR; also takes an issue key to revise a specific story.
---

# Revise a story

The story already has an implementation under review that was sent back. Fix that implementation; do not start over.

## 1. Claim

When `implement-next` handed the story over, it is already claimed and read. Started directly with an issue key, load `implement-next` with that key instead: it claims the story, sees its branch or PR and hands it over here.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/revise-story.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## revise-story` section (the heading matched ignoring case and backticks), and `revise-story.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that the change is reviewed and nothing is committed or pushed before the review's findings are all in (`build-change.md`, *Review the code*), keeping the state of work only in the task backend, and never writing a secret anywhere. `implement-next`'s and `plan-next`'s overrides were already read by `implement-next`, which every run of this skill comes through, and they apply to the steps of `build-change.md` and `record-lessons.md` (`implement-next`'s) and of `read-story.md` (`plan-next`'s); where they conflict with `revise-story`'s, `revise-story`'s win. The review pass reads its own (`review-code`).

**Shared files.** `read-story.md`, `build-change.md` and `record-lessons.md` below are in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read them now, before changing anything. If a shared file cannot be read, say so and stop; never carry on from memory.

## 2. Find the existing work and its feedback

- Check out the story's existing branches (`feature/<KEY>`, or `feature/<KEY>-<slug>` for each alternative `implement-alternatives` built). Leave out an alternative whose PR was closed without merging: the reviewer rejected it, so it is not reopened in step 4. Merge the latest default branch into a branch only when it conflicts with it (`git merge-tree --write-tree origin/<default> HEAD` reports conflicts, or the PR shows as conflicting); otherwise leave it as it is, since every push re-runs the PR's CI and testing against the latest default branch is the merge queue's or branch protection's job. Merge rather than rebase: the reviewer has already seen these commits.
- Gather the feedback that has not been addressed yet with the `review-feedback` skill, for `implementation <KEY>`: the PRs, the comments on the branches' commits and the story's comments. Weigh it as `read-story.md`'s *Reading a refinement thread* describes.

If you cannot tell why the story was sent back, comment on the story asking, leave it In Progress, and stop.

## 3. Fix

Follow `build-change.md` with the feedback as the specification for this iteration, correcting `plans/<KEY>.md` where the feedback contradicts it. Each review pass also gets the feedback and the branch's full diff against the default branch, and checks that each item was addressed.

- **One fix per cause.** Before fixing, group the feedback by cause: the same point raised by two reviewers, the same problem in two parts of the change, the same rule broken in several files. Fix each group once.
- **A cited rule applies to the whole change.** When feedback cites a written rule of the project (its `CLAUDE.md`, a coding guideline), apply it to every file the branch changes, not only the line commented on, so the reviewer does not find it again. The reviewer checks the whole diff against that rule too. Feedback that names a defect rather than a rule is fixed the way a review finding is (`build-change.md`, *Fix the findings*, the numbered steps): state the rule it breaks, apply it to every file the branch changes, write the tests before the fix, then fix the cause.

## 4. Push and hand back

1. Commit and push the existing branches: all the feedback in one commit and one push per branch, because each push re-runs the PR's CI. Bring the PR description's review sections (`build-change.md`, *Review sections*) up to date with this revision's review, and post its deferred review findings (`build-change.md`, *Hand back*).
2. Reply to each piece of feedback where it was left — the PR thread, the commit, or the story — with how it was addressed, or why not. For a group fixed once, reply in every place of the group with the same commit, and name the other places it answers. `review-feedback` counts a reply only in the place the feedback is, so an answer given elsewhere leaves it looking unaddressed. Reopen a closed PR, or open a new one referencing it if it cannot be reopened.
3. Transition the story to `In Review` — unless the review found something that blocks it: then push the branches all the same, leave the story In Progress, and comment the `**Blocked**` note (`build-change.md`, *Hand back*). Once a person has done the `needs-human` tasks and sent the story back, this skill runs again on the same branches.
4. Check out the default branch again, so the next iteration starts from it.

Then follow `record-lessons.md` (*Record what you learned*).
