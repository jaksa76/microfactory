---
name: plan-next
description: Run one planning iteration of the microfactory — claim the next planning-eligible issue from the configured backend, explore the codebase, write plans/<KEY>.md, have it reviewed and corrected by fresh agents (review-plan), push it, and put the issue up for plan review. Hands stories whose plan was sent back — or, with auto_revise_plan on, plans awaiting review with unaddressed feedback — to revise-plan. Takes the issue key work-next chose; without one, lets work-next choose among planning work only, so it still runs as a /loop target of its own (e.g. /loop 10m /microfactory:plan-next); also takes an issue key to plan a specific issue.
---

# Plan the next issue

One planning iteration: claim → explore → write plan → review it → push → request review. Do **not** implement anything in this mode.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

**Shared files.** `read-story.md`, `analyze-change.md`, `write-plan.md` and `publish-plan.md` below are in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read them now, before claiming anything. If a shared file cannot be read, say so and stop; never carry on from memory.

## 2. Prepare the working tree

Plan in the checkout as it is. It may be shared with a person, or left on a feature branch by the last implementation, so it may have uncommitted changes or be on another branch. Neither stops planning. Planning never stashes, resets or switches branches, and never commits anything but the plan.

- `git fetch origin`. When the checkout is on the default branch, also pull it (`git pull --no-rebase`). A pull that fails because of local changes is not fatal: warn and continue with what is there.
- If the checkout is not on the default branch, or has uncommitted changes, warn: name the branch and the changed files. The code you explore then includes work that is not on the default branch, but the plan still describes a change to the default branch. Do not build on that work as if it were there. Where it matters, read the default branch's version of a file (`git show origin/<default>:<path>`), and say in the plan's **Risks / Edge Cases** which branch and uncommitted changes it was written next to.
- Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/plan-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## plan-next` section (the heading matched ignoring case and backticks), and `plan-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that planning implements nothing and commits nothing but the plan, that the plan is reviewed before it is published (`review-plan`), keeping the state of work only in the task backend, and never writing a secret anywhere.

## 3. Claim an issue

- **No argument**: the `work-next` skill chooses the story — follow it restricted to the planning rows (a plan to revise first, then a new plan, within `max_planned_ahead`). It comes back here with a key.
- **With an issue key from a person**: `claim planning <key>` — view that issue, assign it to yourself, verify the assignment, and transition it to `Planning` (best effort) instead of searching. A person's key is an explicit request: it skips `work-next`'s limit checks, and a claim lost to another worker ends the iteration.
- **With an issue key chosen by `work-next`**: claim it the way `work-next` says (its *Hand over* step). A lost claim goes back to `work-next` for its next candidate.

A story can arrive here with a plan already under review: sent back to its initial status by a reviewer, or — with `auto_revise_plan: true` — still `Awaiting Plan Review` with unaddressed feedback that `work-next` found. It goes to `revise-plan` (below).

**Read the story.** Follow `read-story.md`: the complete issue, then its thread.

**Get context.** A story planned as if it were the last can pick a design the next story has to undo, or duplicate one already planned. Read four kinds of neighbour:

- **The parent.** When the issue is a child of a larger story, feature or epic, read the parent to see how this issue fits into it.
- **Behind it: the plans in flight.** These are the stories with a plan that is not implemented yet. They are changes that land before this one. List them with the `tasks` skill's `list in awaiting_plan_review plan_approved`, leave out this issue, and read each one's `plans/<KEY>.md` in full from the default branch (`git show origin/<default>:plans/<KEY>.md` when the checkout is elsewhere). An item without a plan file has nothing to read. When there are more than about ten, read the **Summary** and **Files to Change** of each, and the rest only of those that touch what this issue touches.
- **Beside it: the work in review.** These are stories already implemented on a feature branch that is not merged yet, so they land before or alongside this one. List them with `git branch -r --no-merged origin/<default> --list "origin/feature/*"` (after step 2's fetch), leave out this issue's own branches, and take each one's changed files with `git diff --name-only origin/<default>...<branch>`. Only the file lists for now; step 5 reads the diffs that matter.
- **Ahead of it: the next stories.** These are the first `plan_lookahead` items of `tasks find planning` and of `tasks find implementation`, leaving out this issue. Read only the title and description `find` returns and do not `view` each, so the cost stays bounded. A missing `plan_lookahead` key means 5, and 0 turns the lookahead off.

Use them to choose a design that builds on the plans in flight and the work in review rather than around them, and leaves room for what is coming. Name the dependencies and the files this plan shares with another in the plan's **Context** and **Risks**. Never design for a future story: doing so is speculative generality, and that story may change or never come.

**If the story already has a plan** — `plans/<KEY>.md` exists on the branch plans are published to — it was sent back from review: load the `revise-plan` skill and follow it instead of the steps below.

## 4. Analyze the change

Follow `analyze-change.md`.

## 5. Write the plan

Follow `write-plan.md`, with the neighbours from step 3.

## 6. Review the plan

Load the `review-plan` skill and follow it, with the complete issue and its settled thread (step 3), the plan, the neighbours you read (step 3) and the state of the checkout (step 2). It hands the plan to fresh reviewers, corrects it from their findings and hands back the review sections. Publish only once it has handed back.

## 7. Publish and request review

Follow `publish-plan.md`.

Handle **one issue per iteration**.
