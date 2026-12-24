---
name: revise-plan
description: Revise a story's plan from its review feedback — a reviewer commented on the plan and a human moved the story back to its initial status, or, with auto_revise_plan on, work-next found unaddressed feedback on a plan still Awaiting Plan Review. Gathers the unaddressed feedback, corrects the existing plans/<KEY>.md, has the revision reviewed (review-plan), pushes it, replies to the feedback and puts the story back up for plan review. Loaded by plan-next when the claimed story already has a plan; also takes an issue key to revise a specific plan.
---

# Revise a plan

The story already has a plan under review that drew feedback. Correct that plan; do not start over. Do **not** implement anything.

## 1. Claim

When `plan-next` handed the story over, it is already claimed and read. With an issue key argument, do `plan-next` steps 1–3 for that key first.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/revise-plan.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## revise-plan` section (the heading matched ignoring case and backticks), and `revise-plan.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that planning implements nothing and commits nothing but the plan, that the revised plan is reviewed before it is published (`review-plan`), keeping the state of work only in the task backend, and never writing a secret anywhere. `plan-next`'s overrides were already read by its step 2, whichever way this skill started, and they apply to `read-story.md` and to the analysis, plan-writing, review and publishing steps this skill borrows from it; where they conflict with `revise-plan`'s, `revise-plan`'s win.

**Shared files.** `read-story.md` below is in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read it now, before changing anything. If a shared file cannot be read, say so and stop; never carry on from memory.

## 2. Gather the feedback

Gather the feedback that has not been addressed yet with the `review-feedback` skill, for `plan <KEY>`: the issue's comments, the comments on the plan's commits, and any PR that changes it. Weigh it as `read-story.md`'s *Reading a refinement thread* describes. An answer in the refinement thread that is newer than the plan is feedback too.

If you cannot tell why the plan was sent back, comment on the story asking, leave it in `Planning`, and stop.

## 3. Revise

Read `plans/<KEY>.md` from the branch plans are published to. Redo `plan-next`'s analysis (*Analyze the change*) as far as the feedback reaches — a reviewer who picks a different alternative in **Choices** changes **Files to Change** and **Risks** too — and edit the plan in place, keeping its sections (`plan-next`, *Write the plan*). Where the feedback settles a product question, record the answer in the **Summary**, as for a refinement thread.

The plan must still be executable by another agent with no context beyond the repo and the plan, so do not write it as a diff against the previous version or refer to the review for the reasons.

## 4. Review the revision

Review the revised plan as `plan-next`'s *Review the plan* describes, and give `review-plan` the feedback gathered in step 2 as well: its reviewers check that each piece was addressed, and that the revision did not break what the rest of the plan relied on.

## 5. Publish and hand back

1. Publish as `plan-next`'s *Publish and request review* describes, with the commit message `Revise plan for <KEY>`: all the feedback in one commit and one push. Its link comment is replaced by the replies below and one comment carrying the review sections `review-plan` handed back (and a pull request's description, where the plan is reviewed as one, has its review sections brought up to date).
2. Reply to each piece of feedback where it was left — the issue, the commit, or the PR thread — with how the plan now addresses it, or why it does not. `review-feedback` counts a reply only in the place the feedback is, so an answer given elsewhere leaves it looking unaddressed.
3. Transition the story to `Awaiting Plan Review`.

On the `todo` backend, do 2–3 before 1 and commit the item with the plan, as `plan-next`'s *Publish and request review* says for its own steps.

Handle **one issue per iteration**.
