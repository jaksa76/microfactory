---
name: revise-story
description: Revise a story whose implementation was sent back — a reviewer rejected or commented on its PR and a human moved the story back to Plan Approved, or, with auto_revise_implementation on, implement-next found unaddressed review feedback on a story still In Review. Finds the story's existing feature branches and PRs, gathers the unaddressed review feedback, fixes the existing implementation, pushes, replies to the feedback and returns the story to In Review. Loaded by implement-next when the claimed story already has a branch or PR; also takes an issue key to revise a specific story.
---

# Revise a story

The story already has an implementation under review that was sent back. Fix that implementation; do not start over.

## 1. Claim

When `implement-next` handed the story over, it is already claimed and read — skip to step 2. With an issue key argument, do `implement-next` steps 1–3 for that key first.

## 2. Find the existing work and its feedback

- Check out the story's existing branches (`feature/<KEY>`, or `feature/<KEY>-<slug>` for each alternative `implement-alternatives` built). Leave out an alternative whose PR was closed without merging: the reviewer rejected it, so it is not reopened in step 4. Merge the latest default branch into a branch only when it conflicts with it (`git merge-tree --write-tree origin/<default> HEAD` reports conflicts, or the PR shows as conflicting); otherwise leave it as it is, since every push re-runs the PR's CI and testing against the latest default branch is the merge queue's or branch protection's job. Merge rather than rebase: the reviewer has already seen these commits.
- Gather the feedback that has not been addressed yet with the `review-feedback` skill, for `implementation <KEY>`: the PRs, the comments on the branches' commits and the story's comments. Weigh it as `plan-next`'s *Reading a refinement thread* describes.

If you cannot tell why the story was sent back, comment on the story asking, leave it In Progress, and stop.

## 3. Fix

Follow `implement-next` steps 6–8 with the feedback as the specification for this iteration, correcting `plans/<KEY>.md` where the feedback contradicts it. The cold reviewer also gets the feedback and the branch's full diff against the default branch, and checks that each item was addressed.

- **One fix per cause.** Before fixing, group the feedback by cause: the same point raised by two reviewers, the same problem in two parts of the change, the same rule broken in several files. Fix each group once.
- **A cited rule applies to the whole change.** When feedback cites a written rule of the project (its `CLAUDE.md`, a coding guideline), apply it to every file the branch changes, not only the line commented on, so the reviewer does not find it again. The cold reviewer checks the whole diff against that rule too.

## 4. Push and hand back

1. Commit and push the existing branches: all the feedback in one commit and one push per branch, because each push re-runs the PR's CI. Push to the story's existing branches only, in every repository the story changed: never push a new branch for the revision (no `-v2` or `-fix` copies) and never force-push, so each PR keeps its branch and its history. Delete any temporary local branch before the iteration ends.
2. Reply to each piece of feedback where it was left — the PR thread, the commit, or the story — with how it was addressed, or why not. For a group fixed once, reply in every place of the group with the same commit, and name the other places it answers. `review-feedback` counts a reply only in the place the feedback is, so an answer given elsewhere leaves it looking unaddressed. Reopen a closed PR, or open a new one referencing it if it cannot be reopened.
3. Transition the story to `In Review`.

Then do `implement-next` step 10.
