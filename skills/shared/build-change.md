# Build a change

Shared steps, not a skill: `implement-next`, `revise-story` and `implement-alternatives` follow all of them, `fix-pipelines` only *Review the code*.

**You need:** a prepared branch; whether this is feature-branch mode (the change goes to a PR) or direct mode (it goes straight to the default branch); and a specification — a plan, the issue, one alternative, or review feedback.
**You hand back:** an uncommitted, reviewed and tested change; the review sections; the deferred findings; anything that blocks it.
**Never here:** claim, commit, push, or change the story's status.
**Overrides:** `implement-next`'s apply to these steps; the calling skill's own win.

## Implement

- **Read the project's rules from the checkout first.** Read every `CLAUDE.md`/`AGENTS.md` from the repository root down to each folder the change touches, and the guides they point to, from the checkout as it is now (after the calling skill's pull) — not a copy already in your context. A long-running loop session loads instruction files once, possibly from a checkout that was stale at the time, and a rule added since is missing from that copy.
- Follow the plan. If implementing reveals the plan is wrong, correct the plan file too so it matches what was built. Without a plan file, the issue and its thread play that role and there is nothing to correct — whether the divergence is worth recording anywhere is decided at the end of the iteration.
- Implement the change following existing style and conventions, and add or update tests.
- **Keep a parity table when the same behaviour lives in more than one place** — two platforms, two services, two copies of the same logic; the project's `CLAUDE.md`/`AGENTS.md` may name the places that must stay in step. One row per rule, stated in a sentence ("a refused save leaves no failure notice"), with the file and function that implements it on each side and any deliberate difference with its reason. Start from the rules the plan lists, and add a row for every rule you find while building. The table goes in the plan's **Parity** section (add the section if the plan has none; without a plan file it lives only in the PR description) and in the PR description (*Review sections*). Build one side first, then write the second from the first side's code and the table — never both sides in parallel from the plan's prose, and never by two agents that cannot see each other's code: copies written from the same prose drift, and the code and its tests share whichever wrong assumption each author made.
- Build the project and run the tests your change affects; they must pass, so the reviewers do not read broken code. The full suite waits for the end of the review (*Run the full tests*): any fix the review leads to would invalidate an earlier run.

Do not commit yet — the two steps below are part of the same change, and one iteration produces one commit.

## Verify the behaviour

Confirm what you built actually works, beyond its tests. This comes before the review, because it fixes code the review should see.

Skip this when the change has no UI surface. Otherwise run the affected part of the application, take screenshots of the functionality this issue implemented, and fix defects in **that** functionality: missing empty, loading or error states, broken layout, obvious accessibility problems.

Anything wider, such as improvements to screens this issue did not touch, is a pre-existing problem, handled as *Fix the findings* says: filed as a task in feature-branch mode, fixed in place in direct mode.

## Review the code

Review the whole change and fix what the review finds, in passes, so that nothing reaches the commit unreviewed. The `review-code` skill runs one pass and hands back findings; this step decides how many passes run, fixes the findings between them, and runs the full tests once the passes are over.

### Decide how many passes

`review_passes` in config is the most **cold reviews** — by fresh agents that did not write the change — an implementation gets. A missing key means **2**, unless an older config says `deep_review: false`, which means 0. Labels override it per issue: `skip-review` makes it 0, `needs-review` makes it 2 where it would be 0, and `skip-review` wins if an issue carries both.

**0 does not mean no review.** It means one **shallow review**: you review the change yourself, once, with the same brief. There is never a second shallow pass: another pass exists to put fresh eyes on the change and its fixes, and the author re-reading its own fixes is not that.

### Run the passes

For each pass, load the `review-code` skill and follow it, with:

- the complete issue and its settled thread answers, and `plans/<KEY>.md` (or that there is none);
- the full diff as it is now — the implementation, the fixes from *Verify the behaviour* and those of the earlier passes together;
- the parity table, when the change has one;
- whether the pass is cold or shallow;
- every earlier pass's findings and what became of each.

Then fix what it found (*Fix the findings*) and run the next pass. Stop when:

- a pass finds nothing — with a limit of 2, a clean first pass is the only one;
- the limit is reached. The last pass's findings are fixed like any others, and what stays open goes to a person (*Review sections*);
- the pass was shallow, by configuration or because the environment could not run a separate agent.

A pass whose findings were all rejected or deferred is not one that found nothing: the next pass is where those decisions can be contested.

Neither the full tests nor the commit begin while a finding is outstanding. If one arrives after the full tests ran, act on it and run them again before committing.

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

This is what `revise-story` does with a written rule cited in human feedback, applied to every finding.

**Some findings you cannot set aside alone**: a finding with a security consequence, a finding that a written rule of the project is broken, and a finding about a defect in the plan.

- **Feature-branch mode:** fix it, or list it as open (*Review sections*) for a person to rule on in the PR. A plan defect whose fix would change what the approved plan settled is listed as open rather than fixed.
- **Direct mode:** there is no PR for a person to rule in, so the call is yours, and nothing is left open. Fix it — a plan defect included, correcting the plan file — unless it is plainly wrong because it misreads the code; then reject it and give the reason in the review sections.

**A finding you cannot fix on your own** needs something outside your reach: a credential, a change outside the repository, infrastructure that does not exist, access you do not have. In either mode, file it as a task with `tasks create`, labelled `needs-human` so that no factory session claims it, its body saying what is needed, naming this story, the rule, where it is broken and the scenario. Then decide whether it **blocks** this story: it does when shipping without its fix would leave the default branch worse — a security hole, broken behaviour, data loss, failing tests. A security finding you cannot fix always blocks. One that only keeps the change from being useful yet (a key nobody has set) does not: the change goes ahead, and the finding is listed under *Review findings not fixed* with the task's key. Where the project does not let the factory create work items, describe what is needed where the task's body would have said it — in the blocked note (*Hand back*) when it blocks, under *Review findings not fixed* when it does not.

**Every finding not fixed is recorded where the human reviewer reads it** — the review sections (*Review sections*), with its severity and the reason — whether rejected, deferred or pre-existing. Your report to the session is not enough: a person rules on these, and a rejection they cannot see they have to rediscover.

- **Deferred to a later story:** only a story that has not been started can take it — one in its initial or plan-approved status. Write nothing to it yet: a deferral is final only once the last pass has had its chance to contest it and the change exists, so the calling skill posts it after the push (*Hand back*). That story's planner and implementer read its thread before building. A finding with no unstarted story to take it is not deferred: it is open in this PR (in direct mode, fixed here).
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

Once the last pass's findings are fixed, and before the commit, run the project's full test suite, and the e2e tests covering the affected area if the project has any that can run in this environment. This happens whether or not the review changed anything: it is the iteration's only full run, unless the calling skill has to resolve a conflict before it pushes. They must pass; a failure this change did not cause is a pre-existing problem, handled as above.

Fix what fails, running the affected tests as you go, then run the full tests again. The passes did not see these fixes:

- One that leaves the reviewed behaviour and design as they were (a stale test, a caller that was missed) needs no further review.
- One that changes them gets another pass (*Run the passes*) if `review_passes` has any left, and the full tests run again after it. With none left, say in the PR description (in direct mode, the commit message) what changed after the review.

## Hand back

The change is now built, reviewed, tested and uncommitted. Hand the calling skill the review sections, the findings deferred to later stories, and anything that blocks the change. The calling skill commits and pushes, and posts the two notes below; what they say and when they are allowed is set here.

**Deferred review findings.** A deferral that still stands is posted once the change exists — never earlier, and never for a blocked story, whose review runs again when it resumes. Each is a comment on the story it was deferred to, with the `tasks` skill's `comment`, opening with the marker line `**Deferred review finding**`, naming this story and its PR (in direct mode, the commit), the rule, where it is broken and the scenario. On the todo backend, where a comment is an edit to the TODO file, make that edit before committing so it goes into this commit, naming the branch since the commit does not exist yet: the note then reaches the default branch exactly when the change does, and never if the PR is closed.

**Blocked.** The change is blocked when the review found something that blocks it (*Fix the findings*), or the tests cannot be made to pass. The calling skill keeps the work on a pushed branch and leaves the story In Progress. It comments on the issue once, opening with the marker line `**Blocked**`: what blocks it, and the `needs-human` tasks that must be done first. That comment is about this issue's state, which is the backlog's business; what was learned on the way is recorded separately.
