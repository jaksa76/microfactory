---
name: implement-next
description: Run one implementation iteration of the microfactory — claim the issue it is given, follow its approved plan (or, with auto_plan on, write one first and treat it as approved), implement it, run the affected tests, verify the behaviour in the UI, review the code, run the full tests, push (directly or via a feature branch + PR), and update the issue. Hands stories labelled make-alternatives to implement-alternatives, and stories sent back from review — or, with auto_revise_implementation on, stories in review with unaddressed review feedback — to revise-story. Works the issue key it is given, by work-next or a person; without one, lets work-next choose among implementation work only, so it still runs as a /loop target of its own (e.g. /loop 20m /microfactory:implement-next).
---

# Implement the next issue

One implementation iteration: claim → settle the plan → implement → verify → review → run the full tests → push → update the issue → record what you learned.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

**Shared files.** `build-change.md` below is in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read it now, before claiming anything. If a shared file cannot be read, say so and stop; never carry on from memory.

## 2. Prepare the working tree

Check out the default branch and pull it (`git checkout <default>`, `git pull --no-rebase`). The previous iteration may have left the checkout on a story's feature branch, and everything this iteration reads — the overrides, the project's instruction files, the code a new branch starts from — must come from the up-to-date default branch. If uncommitted changes stop the checkout, do not stash or discard them: they are somebody's work. Report them and end the iteration.

Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/implement-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## implement-next` section (the heading matched ignoring case and backticks), and `implement-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that the change is reviewed and nothing is committed or pushed before every pass's findings are in ("skip the review" and "skip the second pass" are ignored: that is `review_passes`' and the review labels' to choose), that the findings `build-change.md`'s *Fix the findings* names cannot be set aside alone, that every finding not fixed goes into the review sections, keeping the state of work only in the task backend, and never writing a secret anywhere. This skill borrows `plan-next`'s analysis, plan-writing and thread-reading steps: read `plan-next`'s overrides the same way (`plan-next.md` and `general.md`'s `## plan-next` section) and apply them to those steps; where they conflict with `implement-next`'s, `implement-next`'s win. The review pass reads its own (`review-code`).

## 3. Claim an issue

- **No argument**: the `work-next` skill chooses the story — follow it restricted to the implementation rows (a story to revise first, then a new story, within `max_in_review` and the stories' dependencies). It comes back here with a key.
- **With an issue key from a person**: `claim implementation <key>` — view that issue, assign it to yourself, verify the assignment, and transition it to `In Progress` (best effort) instead of searching. A person's key is an explicit request: it skips `work-next`'s limit checks, and a claim lost to another worker ends the iteration.
- **With an issue key chosen by `work-next`**: claim it the way `work-next` says (its *Hand over* step). A lost claim goes back to `work-next` for its next candidate.

A story can arrive here already in review: sent back by a reviewer to the status implementation starts from, or — with `auto_revise_implementation: true` — still `In Review` with unaddressed feedback that `work-next` found. Step 4 hands it to `revise-story`.

**Read the complete issue** the claim returned, as `plan-next` step 3 describes: acceptance criteria and other content fields are requirements, and the attachments that bear on the change are downloaded outside the checkout and looked at. A plan does not replace this — it may have been written before a field or an attachment changed.

**Then read the issue's comments** with the `tasks` skill's `comments`. Refinement happens in the thread, not in the issue body — `refine-story` posts questions there and the product owner answers beneath them, so the thread is part of the specification. Load `plan-next` and follow its *Reading a refinement thread* section to resolve it. Do this even when a plan already exists: the plan may predate the answers, and where the two disagree the thread is newer — follow it and correct the plan file.

## 4. Decide on a feature branch

If the story has a `feature/<KEY>` branch but no PR, and a `**Blocked**` note in its thread (step 7), it was blocked and a person has sent it back to be resumed: check out the branch, merge the latest default branch into it, and carry on from step 5 with the work already there. The `needs-human` tasks the note names are done. Its mode does not change: in direct mode, step 7 merges the branch into the default branch.

Otherwise, if the story already has a feature branch or PR, it was sent back from review: load the `revise-story` skill and follow it instead of the steps below.

If the issue has a `make-alternatives` label, load the `implement-alternatives` skill and follow it instead of the steps below. It builds each alternative on its own feature branch, whatever the settings below say.

Otherwise, use a feature branch when `feature_branches: true` in config **or** the issue has a `needs-branch` label; a `skip-branch` label overrides both and forces direct-to-default. When branching, create `feature/<KEY>` from the latest default branch — or, when the plan's `**Depends on:**` line names a story that is in review on a feature branch, from the latest of that branch, so the story is built on the work it needs. Its PR still targets the default branch; say in its body which story's unmerged changes it contains and that it merges after that one.

## 5. Settle the plan

Three cases, in this order:

1. **`plans/<KEY>.md` exists** — it is the **approved plan**, use it as written. An existing plan is followed whatever the setting below says.
2. **No plan and `auto_plan: true`** — write one now: load the `plan-next` skill and follow its analysis and plan-writing steps (its steps 4 and 5) to produce `plans/<KEY>.md`. Treat that plan as **approved** and carry straight on to the implementation — do not stop for review and do not transition the issue to `Awaiting Plan Review`.
3. **No plan and `auto_plan` off** — implement without a plan file. The complete issue and its resolved refinement thread are the specification. Still do `plan-next`'s **analysis** (its step 4) and carry the conclusions into the implementation: what is dropped here is the document and its self-approval, never the thinking.

A missing `auto_plan` key means **false** — planning happens through `plan-next`, with a human approving the plan, unless a project asks for it here.

If the plan is stale — for example, relevant files have been changed and don't match the plan — update the plan before continuing with the implementation.

This setting never lets an issue skip planning that was meant to have one: a `needs-plan` issue is not implementation-eligible until its plan is approved, whatever `auto_plan` says. Eligibility is the `tasks` skill's rule and this does not touch it.

## 6. Build the change

Follow `build-change.md` from *Implement* to *Hand back*, with the plan as the specification — or, where step 5 settled on no plan file, the complete issue and its thread. It hands back the change uncommitted.

## 7. Commit, push, and update the issue

Commit the implementation and the review fixes together, with a brief, descriptive message — including the plan file when this iteration wrote it. In direct mode there is no PR, so the message's body carries what the PR description below would.

**Deferred review findings** that still stand are posted as `build-change.md`'s *Hand back* says, after the push below — in feature-branch mode, once the PR is open, so the note can name it.

**What the review left goes to the human reviewer.** The PR description carries, besides the reference to the issue, the review sections (`build-change.md`, *Review sections*).

**Feature-branch mode:**
1. Push the feature branch.
2. Open a PR against the default branch: title `[<KEY>] <summary>`, with the description above. On Azure Repos from Windows, send the body as the Azure DevOps backend's *Multi-line text on Windows* says.
3. Comment the PR URL on the issue and transition it to `In Review`.
4. Check out the default branch again, so the next iteration starts from it.

**Direct mode:**
1. When the story was resumed on `feature/<KEY>` (step 4), merge that branch into the default branch and delete it, locally and on the remote. Push the default branch.
2. Transition the issue to `Done`. The commit is the record; nothing is commented on the issue. In direct mode the review leaves nothing open for a person.

Issue updates after the code is pushed are best effort: if the PR comment or the transition fails, warn and finish — the pushed code is the important artifact.

**Blocked.** If you cannot complete the implementation (`build-change.md`, *Hand back*), do **not** transition the issue to Done, and push nothing to the default branch. Keep the work: commit it on `feature/<KEY>` (in direct mode, create the branch where you are) and push that branch, but open no PR, since nothing is finished for a person to review. Post the `**Blocked**` note. Leave the issue In Progress and assigned, so no session claims it, and check out the default branch again, so the next iteration starts from it. Once the blockers are done, a person moves the story back to the status it is implemented from, unassigned, and the session that claims it resumes from the branch (step 4). Step 8 still applies separately to anything durable you learned on the way.

## 8. Record what you learned

An iteration that went as predicted records nothing — finish and stop. But when it diverged from what the issue, the thread or the plan led you to expect, that divergence exists nowhere but in your context right now, and the next iteration starts cold. Write it where it will be read again.

**Nothing goes on the issue.** The backlog is a progress indicator, not a filing cabinet; a comment there is read once, by nobody. Route what you learned by its shape:

| What you learned | Where it goes |
|---|---|
| A durable fact about this project, short and relevant to any future change | `CLAUDE.md` — or `AGENTS.md`, whichever the project uses |
| A procedure — how something is done here, in steps | a new skill, whose `description` names when to use it |
| Reference material too bulky for either | `docs/LESSONS-<subject>.md`, pointed at from whichever file above names the trigger |
| A judgement about what ought to change | `docs/LESSONS.md` |

Four rules make this safe to do unattended:

- **Facts go to the instruction file; judgements go to `LESSONS.md`.** A fact is something a future agent could verify in the repo — this build needs that step, that module contradicts the convention it documents. A judgement is what *should* be true. You have seen one iteration, which is not enough to set policy, so write what you found and leave what to do about it to a human.
- **Integrate, do not append.** A fact belongs in the section that already covers its subject, in a line or two of the surrounding prose. No `## Lessons` heading, no dated entries, no issue keys — git already records when and why. If it cannot be said that briefly inside prose that already exists, it is not a fact yet; it is a judgement.
- **Read the destination first, and say nothing if it is already there.** This is what stops a standing condition — an environment that cannot run subagents, a service unavailable in this checkout — from writing the same thing every iteration for as long as the condition lasts. Recurring is not the same as new.
- **Not about this diff, and not about this session.** The commit records the diff. Where you happened to be running is a fact about the environment, not about the project, and belongs in neither destination.

When a `LESSONS-*.md` file is the destination, the pointer to it must name the **situation**, not the topic: "when changing a config key, read `docs/LESSONS-config.md` first" gets followed; "see `docs/LESSONS.md`" does not, because nothing tells a reader when it applies.

A one-off — this plan was wrong, this story did not fit — is usually not durable and is recorded nowhere. It becomes a judgement worth writing down only once you can say it as a pattern: plans here are consistently wrong about X.

Commit what you wrote with the same change, so the lesson and the work that produced it arrive together.

Handle **one issue per iteration**.
