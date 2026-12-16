---
name: implement-next
description: Run one implementation iteration of the microfactory — claim the next implementation-eligible issue from the configured backend, follow its approved plan (or, with auto_plan on, write one first and treat it as approved), implement it, run the tests, verify the behaviour (UI, e2e), review the code, push (directly or via a feature branch + PR), and update the issue. Hands stories labelled make-alternatives to implement-alternatives, and stories sent back from review — or, with auto_revise_implementation on, stories in review with unaddressed review feedback — to revise-story. Intended as a /loop target (e.g. /loop 20m /microfactory:implement-next); also takes an optional issue key to implement a specific issue.
---

# Implement the next issue

One implementation iteration: claim → settle the plan → implement → test → verify → review → push → update the issue → record what you learned.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

## 2. Prepare the working tree

Check out the default branch and pull it (`git checkout <default>`, `git pull --no-rebase`). The previous iteration may have left the checkout on a story's feature branch, and everything this iteration reads — the overrides, the project's instruction files, the code a new branch starts from — must come from the up-to-date default branch. If uncommitted changes stop the checkout, do not stash or discard them: they are somebody's work. Report them and end the iteration.

Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/implement-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## implement-next` section (the heading matched ignoring case and backticks), and `implement-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that the change is reviewed and nothing is committed or pushed before the review's findings are all in (`review-code`), keeping the state of work only in the task backend, and never writing a secret anywhere. This skill borrows `plan-next`'s analysis, plan-writing and thread-reading steps: read `plan-next`'s overrides the same way (`plan-next.md` and `general.md`'s `## plan-next` section) and apply them to those steps; where they conflict with `implement-next`'s, `implement-next`'s win.

## 3. Claim an issue

- **No argument**: with `auto_revise_implementation: true`, first look for an implementation to revise (*Implementations to revise*, below). Otherwise, or when there is none, check the review limit (below), then claim the next implementation-eligible issue with the `tasks` skill's `claim implementation`. If there is no eligible issue, say "No implementation work available." and end the iteration — the loop cadence handles waiting.
- **With an issue key argument**: `claim implementation <key>` — view that issue, assign it to yourself, and transition it to `In Progress` (best effort) instead of searching.

**Check the review limit** when `max_in_review` is set in config and no issue key was given. Count the stories waiting for review with the `tasks` skill's `count in_review`. At or above the limit, start no new story: only a story sent back from review may be claimed, because reworking it is what lets a review finish. Take the eligible issues from `tasks find implementation`, keep those that already have a feature branch (`git ls-remote --heads origin "feature/<KEY>*"` — step 4 hands such a story to `revise-story`), and claim one with `claim implementation among <keys>`. If none is left, say "Implementation paused: N stories awaiting review (max_in_review: M)." and end the iteration, as when no work is available. A missing key means no limit. An issue key given as an argument is a person's explicit request and skips the check.

The count is of `In Review` items, whatever the branching mode: direct mode opens no PRs, so it only counts the stories that got a branch through `needs-branch`. The limit is soft: concurrent sessions can each count N−1 and claim, overshooting by up to the number of implementer sessions. That is accepted; do not re-count after claiming. The limit only gates claiming here — anything else that works on In Review items (keeping PRs mergeable, answering review comments) does not read it.

**Implementations to revise.** With `auto_revise_implementation: true`, a story in `In Review` that has review feedback does not wait for a human to move it back to `Plan Approved`. List the candidates with the `tasks` skill's `find implementation-review`. Taking them best first, check each one with the `review-feedback` skill for `implementation <KEY>`, which reads its PRs, its commits' comments and its issue comments. Claim the first story that has unaddressed feedback and whose review round is over (as `review-feedback` reports it) with `claim implementation <key>`. If that claim fails because another worker won it, go on to the next candidate. A story whose round is still open is skipped, and a later iteration takes it up with all of its feedback at once. Stories with no unaddressed feedback are left alone: the review is still pending or already approved, and merging is a human's call. A missing `auto_revise_implementation` key means **false**, so a story is revised only after a human sends it back.

Revisions come before new work: a story in review is closer to done, and a reviewer who has just commented is waiting for the answer. They also come before the review limit, which they cannot raise: a story being revised is already counted as waiting for review.

**Read the complete issue** the claim returned, as `plan-next` step 3 describes: acceptance criteria and other content fields are requirements, and the attachments that bear on the change are downloaded outside the checkout and looked at. A plan does not replace this — it may have been written before a field or an attachment changed.

**Then read the issue's comments** with the `tasks` skill's `comments`. Refinement happens in the thread, not in the issue body — `refine-story` posts questions there and the product owner answers beneath them, so the thread is part of the specification. Load `plan-next` and follow its *Reading a refinement thread* section to resolve it. Do this even when a plan already exists: the plan may predate the answers, and where the two disagree the thread is newer — follow it and correct the plan file.

## 4. Decide on a feature branch

If the story has a `feature/<KEY>` branch but no PR, and a `**Blocked**` note in its thread (step 9), it was blocked and a person has sent it back to be resumed: check out the branch, merge the latest default branch into it, and carry on from step 5 with the work already there. The `needs-human` tasks the note names are done. Its mode does not change: in direct mode, step 9 merges the branch into the default branch.

Otherwise, if the story already has a feature branch or PR, it was sent back from review: load the `revise-story` skill and follow it instead of the steps below.

If the issue has a `make-alternatives` label, load the `implement-alternatives` skill and follow it instead of the steps below. It builds each alternative on its own feature branch, whatever the settings below say.

Otherwise, use a feature branch when `feature_branches: true` in config **or** the issue has a `needs-branch` label; a `skip-branch` label overrides both and forces direct-to-default. When branching, create `feature/<KEY>` from the latest default branch.

## 5. Settle the plan

Three cases, in this order:

1. **`plans/<KEY>.md` exists** — it is the **approved plan**, use it as written. An existing plan is followed whatever the setting below says.
2. **No plan and `auto_plan: true`** — write one now: load the `plan-next` skill and follow its analysis and plan-writing steps (its steps 4 and 5) to produce `plans/<KEY>.md`. Treat that plan as **approved** and carry straight on to the implementation — do not stop for review and do not transition the issue to `Awaiting Plan Review`.
3. **No plan and `auto_plan` off** — implement without a plan file. The complete issue and its resolved refinement thread are the specification. Still do `plan-next`'s **analysis** (its step 4) and carry the conclusions into the implementation: what is dropped here is the document and its self-approval, never the thinking.

A missing `auto_plan` key means **false** — planning happens in the planner loop unless a project asks for it here. Note that this is the opposite of `deep_review`, where an absent key means true; the two booleans sit next to each other in config and do not default the same way.

If the plan is stale — for example, relevant files have been changed and don't match the plan — update the plan before continuing with the implementation.

This setting never lets an issue skip planning that was meant to have one: a `needs-plan` issue is not implementation-eligible until its plan is approved, whatever `auto_plan` says. Eligibility is the `tasks` skill's rule and this does not touch it.

## 6. Implement

- **Read the project's rules from the checkout first.** Read every `CLAUDE.md`/`AGENTS.md` from the repository root down to each folder the change touches, and the guides they point to, from the checkout as it is now (after step 2's pull) — not a copy already in your context. A long-running loop session loads instruction files once, possibly from a checkout that was stale at the time, and a rule added since is missing from that copy.
- Follow the plan. If implementing reveals the plan is wrong, correct the plan file too so it matches what was built. Where step 5 settled on no plan file, the issue and its thread play that role and there is nothing to correct — step 10 decides whether the divergence is worth recording anywhere.
- Implement the change following existing style and conventions, and add or update tests.
- **Keep a parity table when the same behaviour lives in more than one place** — two platforms, two services, two copies of the same logic; the project's `CLAUDE.md`/`AGENTS.md` may name the places that must stay in step. One row per rule, stated in a sentence ("a refused save leaves no failure notice"), with the file and function that implements it on each side and any deliberate difference with its reason. Start from the rules the plan lists, and add a row for every rule you find while building. The table goes in the plan's **Parity** section (add the section if the plan has none; without a plan file it lives only in the PR description) and in the PR description (step 9). Build one side first, then write the second from the first side's code and the table — never both sides in parallel from the plan's prose, and never by two agents that cannot see each other's code: copies written from the same prose drift, and the code and its tests share whichever wrong assumption each author made.
- Run the project's tests; the work is not done until they pass.

Do not commit yet — the two steps below are part of the same change, and one iteration produces one commit.

## 7. Verify the behaviour

Confirm what you built actually works, beyond the unit tests.

- **UI** — skip when the change has no UI surface. Otherwise run the affected part of the application, take screenshots of the functionality this issue implemented, and fix defects in **that** functionality: missing empty, loading or error states, broken layout, obvious accessibility problems.
- **E2E** — if the project has an e2e suite that can run in this environment, run the tests covering the affected area. Failures block the iteration exactly like unit-test failures.

Anything wider — improvements to screens this issue did not touch, e2e failures that predate it — is a pre-existing problem, handled as `review-code`'s *Fix the findings* says: filed as a task in feature-branch mode, fixed in place in direct mode.

## 8. Review the code

Load the `review-code` skill and follow it, with the complete issue and its settled thread answers, `plans/<KEY>.md` (or that there is none), the full diff of this iteration — the implementation and the fixes from step 7 together — the parity table, when the change has one, and the branching mode step 4 settled. It reviews the whole change and fixes what the review finds, so nothing reaches the commit unreviewed, and hands back the review sections for step 9. Nothing in step 9 begins until it has handed back.

## 9. Commit, push, and update the issue

1. If steps 7–8 changed anything, re-run the project's tests — and the e2e tests from step 7 when the review touched code they cover. They must pass.
2. Commit the implementation and the review fixes together, with a brief, descriptive message — including the plan file when this iteration wrote it. In direct mode there is no PR, so the message's body carries what the PR description below would.

**Deferred review findings** that `review-code` handed back are posted once the change exists — never earlier, and never for a blocked story, whose review runs again when it resumes. Each is a comment on the story it was deferred to, with the `tasks` skill's `comment`, opening with the marker line `**Deferred review finding**`, naming this story and its PR (in direct mode, the commit), the rule, where it is broken and the scenario. Post it after the push below — in feature-branch mode, once the PR is open, so the note can name it. On the todo backend, where a comment is an edit to the TODO file, make that edit before committing so it goes into this commit, naming the branch since the commit does not exist yet: the note then reaches the default branch exactly when the change does, and never if the PR is closed.

**What the review left goes to the human reviewer.** The PR description carries, besides the reference to the issue, the review sections `review-code` handed back (its *Hand back*): *Open review findings*, the parity table and *Review findings not fixed* — and, in direct mode, the pre-existing problems the review fixed in place.

**Feature-branch mode:**
1. Push the feature branch.
2. Open a PR against the default branch: title `[<KEY>] <summary>`, with the description above. On Azure Repos from Windows, send the body as the Azure DevOps backend's *Multi-line text on Windows* says.
3. Comment the PR URL on the issue and transition it to `In Review`.

**Direct mode:**
1. When the story was resumed on `feature/<KEY>` (step 4), merge that branch into the default branch and delete it, locally and on the remote. Push the default branch.
2. Transition the issue to `Done`. The commit is the record; nothing is commented on the issue. In direct mode the review leaves nothing open for a person (`review-code`, *Fix the findings*).

Issue updates after the code is pushed are best effort: if the PR comment or the transition fails, warn and finish — the pushed code is the important artifact.

**Blocked.** If you cannot complete the implementation — `review-code` handed back a finding that blocks it, or the tests cannot be made to pass — do **not** transition the issue to Done, and push nothing to the default branch. Keep the work: commit it on `feature/<KEY>` (in direct mode, create the branch where you are) and push that branch, but open no PR, since nothing is finished for a person to review. Comment on the issue once, opening with the marker line `**Blocked**`: what blocks it, and the `needs-human` tasks that must be done first. Leave it In Progress and assigned, so no session claims it. Once the blockers are done, a person moves the story back to the status it is implemented from, unassigned, and the session that claims it resumes from the branch (step 4). That comment is about this issue's state, which is the backlog's business; step 10 still applies separately to anything durable you learned on the way.

## 10. Record what you learned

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
