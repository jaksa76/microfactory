---
name: implement-next
description: Run one implementation iteration of the microfactory — claim the issue it is given, follow its approved plan (or, with auto_plan on, write one first and treat it as approved), implement it, run the affected tests, verify the behaviour in the UI, review the code, run the full tests, push (directly or via a feature branch + PR), and update the issue. Hands stories labelled make-alternatives to implement-alternatives, and stories sent back from review — or, with auto_revise_implementation on, stories in review with unaddressed review feedback — to revise-story. Works the issue key it is given, by work-next or a person; without one, lets work-next choose among implementation work only, so it still runs as a /loop target of its own (e.g. /loop 20m /microfactory:implement-next).
---

# Implement the next issue

One implementation iteration: claim → settle the plan → implement → verify → review → run the full tests → push → update the issue → record what you learned.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

## 2. Prepare the working tree

Check out the default branch and pull it (`git checkout <default>`, `git pull --no-rebase`). The previous iteration may have left the checkout on a story's feature branch, and everything this iteration reads — the overrides, the project's instruction files, the code a new branch starts from — must come from the up-to-date default branch. If uncommitted changes stop the checkout, do not stash or discard them: they are somebody's work. Report them and end the iteration.

Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/implement-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## implement-next` section (the heading matched ignoring case and backticks), and `implement-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that the change is reviewed and nothing is committed or pushed before every pass's findings are in ("skip the review" and "skip the second pass" are ignored: that is `review_passes`' and the review labels' to choose), that the findings *Fix the findings* names cannot be set aside alone, that every finding not fixed goes into the review sections, keeping the state of work only in the task backend, and never writing a secret anywhere. This skill borrows `plan-next`'s analysis, plan-writing and thread-reading steps: read `plan-next`'s overrides the same way (`plan-next.md` and `general.md`'s `## plan-next` section) and apply them to those steps; where they conflict with `implement-next`'s, `implement-next`'s win. The review pass reads its own (`review-code`).

## 3. Claim an issue

- **No argument**: the `work-next` skill chooses the story — follow it restricted to the implementation rows (a story to revise first, then a new story, within `max_in_review` and the stories' dependencies). It comes back here with a key.
- **With an issue key from a person**: `claim implementation <key>` — view that issue, assign it to yourself, verify the assignment, and transition it to `In Progress` (best effort) instead of searching. A person's key is an explicit request: it skips `work-next`'s limit checks, and a claim lost to another worker ends the iteration.
- **With an issue key chosen by `work-next`**: claim it the way `work-next` says (its *Hand over* step). A lost claim goes back to `work-next` for its next candidate.

A story can arrive here already in review: sent back by a reviewer to the status implementation starts from, or — with `auto_revise_implementation: true` — still `In Review` with unaddressed feedback that `work-next` found. Step 4 hands it to `revise-story`.

**Read the complete issue** the claim returned, as `plan-next` step 3 describes: acceptance criteria and other content fields are requirements, and the attachments that bear on the change are downloaded outside the checkout and looked at. A plan does not replace this — it may have been written before a field or an attachment changed.

**Then read the issue's comments** with the `tasks` skill's `comments`. Refinement happens in the thread, not in the issue body — `refine-story` posts questions there and the product owner answers beneath them, so the thread is part of the specification. Load `plan-next` and follow its *Reading a refinement thread* section to resolve it. Do this even when a plan already exists: the plan may predate the answers, and where the two disagree the thread is newer — follow it and correct the plan file.

## 4. Decide on a feature branch

If the story has a `feature/<KEY>` branch but no PR, and a `**Blocked**` note in its thread (step 9), it was blocked and a person has sent it back to be resumed: check out the branch, merge the latest default branch into it, and carry on from step 5 with the work already there. The `needs-human` tasks the note names are done. Its mode does not change: in direct mode, step 9 merges the branch into the default branch.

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

## 6. Implement

- **Read the project's rules from the checkout first.** Read every `CLAUDE.md`/`AGENTS.md` from the repository root down to each folder the change touches, and the guides they point to, from the checkout as it is now (after step 2's pull) — not a copy already in your context. A long-running loop session loads instruction files once, possibly from a checkout that was stale at the time, and a rule added since is missing from that copy.
- Follow the plan. If implementing reveals the plan is wrong, correct the plan file too so it matches what was built. Where step 5 settled on no plan file, the issue and its thread play that role and there is nothing to correct — step 10 decides whether the divergence is worth recording anywhere.
- Implement the change following existing style and conventions, and add or update tests.
- **Keep a parity table when the same behaviour lives in more than one place** — two platforms, two services, two copies of the same logic; the project's `CLAUDE.md`/`AGENTS.md` may name the places that must stay in step. One row per rule, stated in a sentence ("a refused save leaves no failure notice"), with the file and function that implements it on each side and any deliberate difference with its reason. Start from the rules the plan lists, and add a row for every rule you find while building. The table goes in the plan's **Parity** section (add the section if the plan has none; without a plan file it lives only in the PR description) and in the PR description (step 9). Build one side first, then write the second from the first side's code and the table — never both sides in parallel from the plan's prose, and never by two agents that cannot see each other's code: copies written from the same prose drift, and the code and its tests share whichever wrong assumption each author made.
- Build the project and run the tests your change affects; they must pass, so the reviewers do not read broken code. The full suite waits for the end of the review (step 8, *Run the full tests*): any fix the review leads to would invalidate an earlier run.

Do not commit yet — the two steps below are part of the same change, and one iteration produces one commit.

## 7. Verify the behaviour

Confirm what you built actually works, beyond its tests.

Skip this when the change has no UI surface. Otherwise run the affected part of the application, take screenshots of the functionality this issue implemented, and fix defects in **that** functionality: missing empty, loading or error states, broken layout, obvious accessibility problems.

Anything wider, such as improvements to screens this issue did not touch, is a pre-existing problem, handled as step 8's *Fix the findings* says: filed as a task in feature-branch mode, fixed in place in direct mode.

## 8. Review the code

Review the whole change and fix what the review finds, in passes, so that nothing reaches the commit unreviewed. The `review-code` skill runs one pass and hands back findings; this step decides how many passes run, fixes the findings between them, and runs the full tests once the passes are over.

### Decide how many passes

`review_passes` in config is the most **cold reviews** — by fresh agents that did not write the change — an implementation gets. A missing key means **2**, unless an older config says `deep_review: false`, which means 0. Labels override it per issue: `skip-review` makes it 0, `needs-review` makes it 2 where it would be 0, and `skip-review` wins if an issue carries both.

**0 does not mean no review.** It means one **shallow review**: you review the change yourself, once, with the same brief. There is never a second shallow pass: another pass exists to put fresh eyes on the change and its fixes, and the author re-reading its own fixes is not that.

### Run the passes

For each pass, load the `review-code` skill and follow it, with:

- the complete issue and its settled thread answers, and `plans/<KEY>.md` (or that there is none);
- the full diff as it is now — the implementation, the fixes from step 7 and those of the earlier passes together;
- the parity table, when the change has one;
- whether the pass is cold or shallow;
- every earlier pass's findings and what became of each.

Then fix what it found (*Fix the findings*) and run the next pass. Stop when:

- a pass finds nothing — with a limit of 2, a clean first pass is the only one;
- the limit is reached. The last pass's findings are fixed like any others, and what stays open goes to a person (*Review sections*);
- the pass was shallow, by configuration or because the environment could not run a separate agent.

A pass whose findings were all rejected or deferred is not one that found nothing: the next pass is where those decisions can be contested.

Neither the full tests nor step 9 begin while a finding is outstanding. If one arrives after the full tests ran, act on it and run them again before committing.

Say in your report how many passes ran and whether they stopped on a clean pass or at the limit — or, when the review was shallow, which setting or label chose that, or that no agent could be launched — so a later reader can tell a deliberate skip from a missed step.

### Fix the findings

The reviewer works without your context and will sometimes be wrong: a finding that misreads the code is not a defect, and neither is a suggestion that only prefers a different design than the one the plan or the refinement thread settled. A finding that the plan's design *causes* a defect is not rejected on those grounds (below).

**A finding is a broken rule, not a patch to apply.** Group the findings by cause — the same rule broken in several places is one group — and for each:

1. State the rule in a sentence.
2. Apply it to every file the change touches, not only the place named: the other branches of the same code, other state that causes the same symptom, the other copy of the logic (the parity table's other side), the other edges and positions.
3. **When the finding is about behaviour, write its tests before the fix**, and run them. Cover the reviewer's scenario and at least one case it did not name.
   - The test of the reviewer's scenario must fail, and for the reason the finding gives, not a typo or a missing symbol. If it passes, it has not reproduced the finding: correct the test, or, if the scenario really cannot happen, reject the finding with that test as the reason (within the limits below).
   - A test of another case may already pass: the rule holds there. Keep it if the fix could break that case; never bend it until it fails.
   - Start each test where the user or the caller starts, and reach the broken state only through what they do. A test that sets up by hand what the code should have done (focusing the tree before checking that a tap gives it the keyboard) passes over the bug.
   - Where no automated test can show the behaviour here (it needs a device, or a service that does not run), say so with the finding, and check the fix the closest way there is.
4. Fix the cause, and run the new tests and the ones the fix affects: they pass. The reviewer's hint fixes the one scenario it traced; it is a starting point, not the specification.

A finding with no behaviour behind it (a document, a name, dead code, a text) needs no new test.

This is what `revise-story` does with a written rule cited in human feedback (*A cited rule applies to the whole change*), applied to every finding.

**Some findings you cannot set aside alone**: a finding with a security consequence, a finding that a written rule of the project is broken, and a finding about a defect in the plan.

- **Feature-branch mode:** fix it, or list it as open (*Review sections*) for a person to rule on in the PR. A plan defect whose fix would change what the approved plan settled is listed as open rather than fixed.
- **Direct mode:** there is no PR for a person to rule in, so the call is yours, and nothing is left open. Fix it — a plan defect included, correcting the plan file — unless it is plainly wrong because it misreads the code; then reject it and give the reason in the review sections.

**A finding you cannot fix on your own** needs something outside your reach: a credential, a change outside the repository, infrastructure that does not exist, access you do not have. In either mode, file it as a task with `tasks create`, labelled `needs-human` so that no factory session claims it, its body saying what is needed, naming this story, the rule, where it is broken and the scenario. Then decide whether it **blocks** this story: it does when shipping without its fix would leave the default branch worse — a security hole, broken behaviour, data loss, failing tests. A security finding you cannot fix always blocks. One that only keeps the change from being useful yet (a key nobody has set) does not: the change goes ahead, and the finding is listed under *Review findings not fixed* with the task's key. Where the project does not let the factory create work items, describe what is needed where the task's body would have said it — in the blocked note (step 9) when it blocks, under *Review findings not fixed* when it does not.

**Every finding not fixed is recorded where the human reviewer reads it** — the review sections (*Review sections*), with its severity and the reason — whether rejected, deferred or pre-existing. Your report to the session is not enough: a person rules on these, and a rejection they cannot see they have to rediscover.

- **Deferred to a later story:** only a story that has not been started can take it — one in its initial or plan-approved status. Write nothing to it yet: a deferral is final only once the last pass has had its chance to contest it and the change exists, so step 9 posts it after the push. That story's planner and implementer read its thread before building. A finding with no unstarted story to take it is not deferred: it is open in this PR (in direct mode, fixed here).
- **Contested by a later pass:** fix it, or list it as open (in direct mode, fix it, or reject it again with the reason).
- **Pre-existing problems** — in code the change relies on, not caused by it — are handled by the mode:
  - **Feature-branch mode:** file each as a task with `tasks create`, its body naming this story, the rule, where it is broken and the scenario. The project gates changes on people, and a person triages the backlog the way they review the PR.
  - **Direct mode:** fix it in place, as part of this change and the same way as any finding. The project gates on automation, not on people, and a fix nobody has to schedule is the one that happens. A problem too large to fix within this iteration is filed as a task instead.

  Where the project does not let the factory create work items (its `CLAUDE.md`/`AGENTS.md` or an override says so), a problem that would be filed is fixed in place if it fits this iteration, and otherwise left and listed. An override can choose either way for either mode.

Update any documentation the change invalidates. The full suite does not run between passes.

### Review sections

What the review leaves goes in the PR description (in direct mode, the commit message body), in these sections:

- at the top, under **Open review findings**: every review finding that needs a person's ruling — a security finding, a broken written rule or a plan defect that was not fixed, a contested decision that was not fixed, anything the last pass left open — each with its severity, the rule, where it is broken and why it is open;
- the parity table, when the change has one;
- under **Review findings not fixed**: every other finding that was not fixed — rejected, deferred (and to which story) or pre-existing (and the task filed for it, or why it was neither filed nor fixed) — each with its severity and the reason.

Leave out a heading that would be empty; in direct mode *Open review findings* always is. In direct mode, also list the pre-existing problems fixed in place, so the commit message says what the change fixed beyond the issue.

### Run the full tests

Once the last pass's findings are fixed, and before the commit, run the project's full test suite, and the e2e tests covering the affected area if the project has any that can run in this environment. This happens whether or not the review changed anything: it is the iteration's only full run. They must pass; a failure this change did not cause is a pre-existing problem, handled as above.

Fix what fails, running the affected tests as you go, then run the full tests again. The passes did not see these fixes:

- One that leaves the reviewed behaviour and design as they were (a stale test, a caller that was missed) needs no further review.
- One that changes them gets another pass (*Run the passes*) if `review_passes` has any left, and the full tests run again after it. With none left, say in the PR description (in direct mode, the commit message) what changed after the review.

## 9. Commit, push, and update the issue

Commit the implementation and the review fixes together, with a brief, descriptive message — including the plan file when this iteration wrote it. In direct mode there is no PR, so the message's body carries what the PR description below would.

**Deferred review findings** that still stand after step 8 are posted once the change exists — never earlier, and never for a blocked story, whose review runs again when it resumes. Each is a comment on the story it was deferred to, with the `tasks` skill's `comment`, opening with the marker line `**Deferred review finding**`, naming this story and its PR (in direct mode, the commit), the rule, where it is broken and the scenario. Post it after the push below — in feature-branch mode, once the PR is open, so the note can name it. On the todo backend, where a comment is an edit to the TODO file, make that edit before committing so it goes into this commit, naming the branch since the commit does not exist yet: the note then reaches the default branch exactly when the change does, and never if the PR is closed.

**What the review left goes to the human reviewer.** The PR description carries, besides the reference to the issue, step 8's *Review sections*.

**Feature-branch mode:**
1. Push the feature branch.
2. Open a PR against the default branch: title `[<KEY>] <summary>`, with the description above. On Azure Repos from Windows, send the body as the Azure DevOps backend's *Multi-line text on Windows* says.
3. Comment the PR URL on the issue and transition it to `In Review`.
4. Check out the default branch again, so the next iteration starts from it.

**Direct mode:**
1. When the story was resumed on `feature/<KEY>` (step 4), merge that branch into the default branch and delete it, locally and on the remote. Push the default branch.
2. Transition the issue to `Done`. The commit is the record; nothing is commented on the issue. In direct mode the review leaves nothing open for a person (step 8, *Fix the findings*).

Issue updates after the code is pushed are best effort: if the PR comment or the transition fails, warn and finish — the pushed code is the important artifact.

**Blocked.** If you cannot complete the implementation — the review found something that blocks it (step 8, *Fix the findings*), or the tests cannot be made to pass — do **not** transition the issue to Done, and push nothing to the default branch. Keep the work: commit it on `feature/<KEY>` (in direct mode, create the branch where you are) and push that branch, but open no PR, since nothing is finished for a person to review. Comment on the issue once, opening with the marker line `**Blocked**`: what blocks it, and the `needs-human` tasks that must be done first. Leave it In Progress and assigned, so no session claims it, and check out the default branch again, so the next iteration starts from it. Once the blockers are done, a person moves the story back to the status it is implemented from, unassigned, and the session that claims it resumes from the branch (step 4). That comment is about this issue's state, which is the backlog's business; step 10 still applies separately to anything durable you learned on the way.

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
