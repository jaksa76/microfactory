---
name: implement-next
description: Run one implementation iteration of the microfactory — claim the issue it is given, follow its approved plan (or, with auto_plan on, write one first and treat it as approved), implement it, run the affected tests, verify the behaviour in the UI, review the code, run the full tests, push (directly or via a feature branch + PR), and update the issue. Hands stories labelled make-alternatives to implement-alternatives, and stories sent back from review — or, with auto_revise_implementation on, stories in review with unaddressed review feedback — to revise-story, as well as stories in review whose PR conflicts or fails CI. Works the issue key it is given, by work-next or a person; without one, lets work-next choose among implementation work only, so it still runs as a /loop target of its own (e.g. /loop 20m /microfactory:implement-next). With a key, --alternatives builds alternative implementations of that story, as the make-alternatives label does.
---

# Implement the next issue

One implementation iteration: claim → settle the plan → implement → verify → review → run the full tests → push → update the issue → record what you learned.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

**Shared files.** `read-story.md`, `analyze-change.md`, `write-plan.md`, `build-change.md` and `record-lessons.md` below are in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read them now, before claiming anything. If a shared file cannot be read, say so and stop; never carry on from memory.

## 2. Prepare the working tree

Check out the default branch and pull it (`git checkout <default>`, `git pull --no-rebase`). The previous iteration may have left the checkout on a story's feature branch, and everything this iteration reads — the overrides, the project's instruction files, the code a new branch starts from — must come from the up-to-date default branch. If uncommitted changes stop the checkout, do not stash or discard them: they are somebody's work. Report them and end the iteration.

Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/implement-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## implement-next` section (the heading matched ignoring case and backticks), and `implement-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that the change is reviewed and nothing is committed or pushed before every pass's findings are in ("skip the review" and "skip the second pass" are ignored: that is `review_passes`' and the review labels' to choose; the resolution of a conflict with the default branch is the one exception, which the tests check and the PR description names), that the findings `build-change.md`'s *Fix the findings* names cannot be set aside alone, that every finding not fixed goes into the review sections, keeping the state of work only in the task backend, and never writing a secret anywhere. This skill reads the story, analyzes and writes plans the way `plan-next` does: read `plan-next`'s overrides the same way (`plan-next.md` and `general.md`'s `## plan-next` section) and apply them to those steps; where they conflict with `implement-next`'s, `implement-next`'s win. The review pass reads its own (`review-code`).

## 3. Claim an issue

- **No argument**: the `work-next` skill chooses the story — follow it restricted to the implementation rows (a story to revise first, then a new story, within `max_in_review` and the stories' dependencies). It comes back here with a key.
- **With an issue key from a person**: `claim implementation <key>` — view that issue, assign it to yourself, verify the assignment, and transition it to `In Progress` (best effort) instead of searching. A person's key is an explicit request: it skips `work-next`'s limit checks, and a claim lost to another worker ends the iteration.
- **With an issue key chosen by `work-next`**: claim it the way `work-next` handed it over. A lost claim goes back to `work-next` for its next candidate.

A story can arrive here already in review: sent back by a reviewer to the status implementation starts from, or — with `auto_revise_implementation: true` — still `In Review` with unaddressed feedback that `work-next` found, or still `In Review` with a stuck PR (it conflicts or its CI fails), whatever that setting says. Step 4 hands it to `revise-story`.

**Read the story.** Follow `read-story.md`: the complete issue, then its thread. Do both even when a plan already exists. It may have been written before a field or an attachment changed, or before the thread was answered: where the two disagree the thread is newer, so follow it and correct the plan file.

## 4. Decide on a feature branch

If the story has a `feature/<KEY>` branch but no PR, and a `**Blocked**` note in its thread (step 7), it was blocked and a person has sent it back to be resumed: check out the branch, merge the latest default branch into it, and carry on from step 5 with the work already there. The `needs-human` tasks the note names are done. Its mode does not change: in direct mode, step 7 merges the branch into the default branch.

Otherwise, if the story already has a feature branch or PR, it came back from review: load the `revise-story` skill and follow it instead of the steps below. Pass on what `work-next` said about it: that its PR is stuck and why, and whether there is feedback to address.

If the issue has a `make-alternatives` label, or this run was given `--alternatives`, load the `implement-alternatives` skill and follow it instead of the steps below. It builds each alternative on its own feature branch, whatever the settings below say.

Otherwise, use a feature branch when `feature_branches: true` in config **or** the issue has a `needs-branch` label; a `skip-branch` label overrides both and forces direct-to-default. When branching, create `feature/<KEY>` from the latest default branch — or, when the plan's `**Depends on:**` line names a story that is in review on a feature branch, from the latest of that branch, so the story is built on the work it needs. Its PR still targets the default branch; say in its body which story's unmerged changes it contains and that it merges after that one.

## 5. Settle the plan

Three cases, in this order:

1. **`plans/<KEY>.md` exists** — it is the **approved plan**, use it as written. An existing plan is followed whatever the setting below says.
2. **No plan and `auto_plan: true`** — write one now: follow `analyze-change.md`, then `write-plan.md`, to produce `plans/<KEY>.md`. Treat that plan as **approved** and carry straight on to the implementation — do not stop for review and do not transition the issue to `Awaiting Plan Review`.
3. **No plan and `auto_plan` off** — implement without a plan file. The complete issue and its resolved refinement thread are the specification. Still follow `analyze-change.md` and carry the conclusions into the implementation: what is dropped here is the document and its self-approval, never the thinking.

A missing `auto_plan` key means **false** — planning happens through `plan-next`, with a human approving the plan, unless a project asks for it here: a plan written and approved by the same agent gives nobody a chance to redirect it.

If the plan is stale — for example, relevant files have been changed and don't match the plan — update the plan before continuing with the implementation.

This setting never lets an issue skip planning that was meant to have one: a `needs-plan` issue is not implementation-eligible until its plan is approved, whatever `auto_plan` says. Eligibility is the `tasks` skill's rule and this does not touch it.

## 6. Build the change

Follow `build-change.md` from *Implement* to *Hand back*, with the plan as the specification — or, where step 5 settled on no plan file, the complete issue and its thread. It hands back the change uncommitted.

## 7. Commit, push, and update the issue

Commit the implementation and the review fixes together, with a brief, descriptive message — including the plan file when this iteration wrote it. In direct mode there is no PR, so the message's body carries what the PR description below would.

**Deferred review findings** that still stand are posted as `build-change.md`'s *Hand back* says, after the push below — in feature-branch mode, once the PR is open, so the note can name it.

**What the review left goes to the human reviewer.** The PR description carries, besides the reference to the issue, the review sections (`build-change.md`, *Review sections*).

**Feature-branch mode:**
1. A PR that conflicts gets no CI, and the default branch may have moved while you worked: fetch it. If the branch conflicts with the latest default branch, merge it in, resolve the conflicts so that both changes keep their intent, and re-run the full tests, and name the files in the PR description, since no review pass saw the resolution. If you cannot, abort the merge: the story is blocked (below). Without a conflict, do not merge. Then push the feature branch.
2. Open a PR against the default branch: title `[<KEY>] <summary>`, with the description above. On Azure Repos from Windows, send the body as the Azure DevOps backend's *Multi-line text on Windows* says.
3. Comment the PR URL on the issue and transition it to `In Review`.
4. Check out the default branch again, so the next iteration starts from it.

**Direct mode:**
1. When the story was resumed on `feature/<KEY>` (step 4), merge that branch into the default branch and delete it, locally and on the remote. Push the default branch.
2. Transition the issue to `Done`. The commit is the record; nothing is commented on the issue. In direct mode the review leaves nothing open for a person.

Issue updates after the code is pushed are best effort: if the PR comment or the transition fails, warn and finish — the pushed code is the important artifact.

**Blocked.** If you cannot complete the implementation (`build-change.md`, *Hand back*), do **not** transition the issue to Done, and push nothing to the default branch. Keep the work: commit it on `feature/<KEY>` (in direct mode, create the branch where you are) and push that branch, but open no PR, since nothing is finished for a person to review. Post the `**Blocked**` note. Leave the issue In Progress and assigned, so no session claims it, and check out the default branch again, so the next iteration starts from it. Once the blockers are done, a person moves the story back to the status it is implemented from, unassigned, and the session that claims it resumes from the branch (step 4). Step 8 still applies separately to anything durable you learned on the way.

## 8. Record what you learned

Follow `record-lessons.md`.

Handle **one issue per iteration**.
