---
name: review-code
description: Review an implementation's uncommitted change before it is committed — run the project's mechanical checks, hand the whole change to fresh reviewer agents (the cold review, on by default; with deep_review off or a skip-review label the implementer reviews it once itself), fix the findings as broken rules, run one second cold review that starts with the fixes, and hand back every finding with what became of it for the PR description. Loaded by implement-next, revise-story, implement-alternatives and fix-pipelines at their review step — not for direct use.
---

# Review the code

The calling skill has built and verified a change and not yet committed it. This skill reviews that change and fixes what the review finds, so nothing reaches the commit unreviewed. It commits nothing: the caller commits once this skill hands back.

The caller has read the config, claimed and read the issue (`fix-pipelines` has no issue, and supplies the evidence of the failure in its place), and supplies:

- the complete issue (acceptance criteria and the attachments it downloaded included) and the answers settled in its refinement thread,
- `plans/<KEY>.md`, or that there is none — `implement-alternatives` gives the alternative's description in its place,
- the full diff of the change (`revise-story`: the branch's full diff against the default branch),
- the parity table, when the change has one (`implement-next`, *Implement*),
- whether the change goes through a PR (feature-branch mode) or straight to the default branch (direct mode),
- anything its own skill adds — `revise-story` adds the review feedback, and every pass checks that each item was addressed.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/review-code.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## review-code` section (the heading matched ignoring case and backticks), and `review-code.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: that every implementation is reviewed — with the cold review on, in both passes — and nothing is committed before every pass's findings are in ("skip the review" and "skip the second review" are ignored: who reviews is the `deep_review` setting's and the `skip-review` label's to choose), that the findings *Fix the findings* names cannot be set aside alone, that every finding not fixed goes into the review sections, and never writing a secret anywhere. An override may name the project's own review skill or checklists (*Run the first review*). The calling skill has already read its own overrides; those for its *Review the code* step apply here too, and where they conflict with `review-code`'s, the caller's win.

## 1. Decide who reviews

With the **cold review** on, the review runs in two passes: a **first review** of the whole change, and, once its findings are fixed, **one second review** of the whole change that starts with those fixes. There is no third: what the second review leaves open goes to a person in the PR description. With the cold review off, there is one pass: the first review.

**Who reviews depends on configuration.** A *cold review* — handing the change to fresh agents — is the default; `deep_review: false` in config turns it off for the project. Labels override the config per issue: `needs-review` forces the cold review on, `skip-review` forces it off, and `skip-review` wins if an issue somehow carries both. A missing `deep_review` key means **true** — the cold review is what an unconfigured factory does.

This setting chooses *who* reviews, never *whether*. When the cold review is off, do the first review yourself with the same brief, the same form of findings and the same rules for fixing them: review the whole change, fix the findings, and hand back. There is no second review: it exists to put fresh eyes on the fixes, and the author re-reading its own fixes is not that. What is skipped is the independent reader, and the second review with it. Say in your report that the cold review was skipped and which setting or label skipped it — so a later reader can tell a deliberate skip from a missed step. If the environment cannot run a separate agent at all (launching one fails), do the same and say so: that is a capability the environment lacks, not a configuration choice, and the two are worth telling apart in the report. Agents that only run in the background are not that case; see *Wait for the findings*.

**When it is on, hand the review to fresh agents, not to yourself.** You know why every line is there, so you read the diff as you intended it rather than as it is written; an agent seeing it cold does not.

## 2. Run the mechanical checks

Before anyone reads the diff, run the checks the project's documentation names for changed code — linters, analyzers, format checks, scripts that check written rules over a diff — and fix what they find. A rule a script can check should not cost a reviewer's attention, and a reviewer hunting logic bugs in a large diff does not scan every file for it. Name in the report, and tell the reviewers, any check that could not run here.

## 3. Run the first review

### The brief

The brief comes from this skill, not from you. You supply the inputs the caller gave you, and only these, plus the paths of the project's conventions: every `CLAUDE.md`/`AGENTS.md` from the root down to each folder the change touches, the style guides they point to, and the project's review checklists for the areas the change touches.

Add nothing of your own: not your reasoning for the choices you made (that is the part being tested), not a list of what to look for or where the risk is (it points the reviewer at what you already suspected and away from what you missed), not a word cap or a request for brevity, not "review only this diff", and never a split of the change by platform, folder or layer.

**The project's own review comes first.** If the project has its own code-review skill or review checklists — named in its `CLAUDE.md`/`AGENTS.md` or in an override — the review *is* that skill, or those checklists, run on this change: the reviewing part of the skill on the local diff, not steps that fetch a pull request or post comments. The lenses below cover only what the project's own review does not. Everything else in this skill applies around it: the inputs, the scope, the form of a finding, the parity walk, the effort, how findings are fixed, and, with the cold review on, the second review.

**Otherwise, these lenses**, each over the whole change:

- **Correctness** — the change does what the issue, its thread and the plan require, on every path. Two questions in particular:
  - *Boundaries.* What does the code assume about the other side of each boundary — a server's responses and error messages, an API, an embedded page, a framework, another service? Check each assumption against the real other side: its code, or the framework's documented behaviour. A test that uses a fake is not evidence; the fake was written with the same assumption.
  - *Hostile scenarios* on every stateful path: the same user on two connections or devices; every async call failing; two operations overlapping; an input that changes nothing; leaving and coming back; a long session.
- **Security and abuse** — who may call each new entry point, and is that checked; what a caller can forge; what a buggy or malicious client can make the system do over and over.
- **The plan's non-functional limits** — cost, rates, sizes, performance. Check every new message, request, query or loop against the plan's numbers at the plan's scale; where the plan gives none, at the scale the issue implies.
- **Conventions** — every written rule in the convention files and checklists, checked on every changed file, not on a sample.
- **Tests** — they test the rules the change must keep, each would fail if its behaviour broke, and their fakes behave like the real thing.
- Simplicity, decoupling and clarity where the project states no rule.

**Scope: the diff, and what it relies on.** The reviewer also reads the code the change calls, relies on or makes worse — earlier stories of a stack this branch builds on included — and the third-party components it passes data to, whose source it reads when it is available (the installed package, the vendor's repository). Findings there are marked as outside the diff.

**The plan is under review too.** A defect in the plan itself — "the plan says X, and X causes Y" — is a finding. So is a change that breaks clients already deployed (older app versions, open browser tabs, other consumers of what it alters) when the plan does not say how they keep working.

**Parity.** When the change has a parity table, the reviewer reads each rule's places side by side and checks that they agree, and looks for logic in the diff that has no row.

### The form of a finding

For each finding the reviewer gives:

- the rule that must hold;
- where it is broken — file and line, marked when outside the diff;
- a scenario that shows it;
- its severity, by impact. A finding with a security consequence is never a nit, whatever else it is about. A broken written rule of the project is reported as broken, naming the rule and where it is written — never with a way around it such as "or note it in the plan".

A suggested fix is optional and labelled as a hint. The reviewer also reports which convention files and checklists it actually read. It reads them from the checkout as it is now — not from a copy in its context, which may come from a stale checkout.

### Effort and size

Ask for high effort explicitly for every review agent: an agent runs at its default effort unless the instructions launching it ask for more. For a large change — thousands of changed lines, or several areas of the codebase — split the review by lens, one reviewer per lens (or group of lenses), each over the whole change. Never split it by platform or folder: a reviewer that sees one side cannot see the other side of a rule.

## 4. Wait for the findings

The review is worth having only if it lands before the commit does, so the caller's commit does not begin while a review is outstanding — a reviewer still reading while the push goes out has produced a post-mortem, not a review. Ask for the form that hands you the findings before you continue. Where agents only run in the background, wait for their reports in short steps: a sleep of about ten seconds per call, checking after each one whether they have arrived. A report reaches you only between calls, so never block in one long command, and never end your turn: a subagent whose turn ends has finished, and the reports reach no one. If you use more than one reviewer, launch them together and await all of them; the rule is that findings precede the commit, not that reviewers run one at a time.

The requirement outlives this skill: what has to be true before the commit is that no review finding is still outstanding. The caller re-runs the tests before committing when the review changed something, so a finding arriving after that run invalidates it — act on the finding and run the tests again before committing.

## 5. Fix the findings

The reviewer works without your context and will sometimes be wrong: a finding that misreads the code is not a defect, and neither is a suggestion that only prefers a different design than the one the plan or the refinement thread settled. A finding that the plan's design *causes* a defect is not rejected on those grounds (below).

**A finding is a broken rule, not a patch to apply.** Group the findings by cause — the same rule broken in several places is one group — and for each:

1. State the rule in a sentence.
2. Apply it to every file the change touches, not only the place named: the other branches of the same code, other state that causes the same symptom, the other copy of the logic (the parity table's other side), the other edges and positions.
3. **When the finding is about behaviour, write its tests before the fix**, and run them. Cover the reviewer's scenario and at least one case it did not name.
   - The test of the reviewer's scenario must fail, and for the reason the finding gives, not a typo or a missing symbol. If it passes, it has not reproduced the finding: correct the test, or, if the scenario really cannot happen, reject the finding with that test as the reason (within the limits below).
   - A test of another case may already pass: the rule holds there. Keep it if the fix could break that case; never bend it until it fails.
   - Start each test where the user or the caller starts, and reach the broken state only through what they do. A test that sets up by hand what the code should have done (focusing the tree before checking that a tap gives it the keyboard) passes over the bug.
   - Where no automated test can show the behaviour here (it needs a device, or a service that does not run), say so with the finding, and check the fix the closest way there is.
4. Fix the cause, and run the tests again: they pass. The reviewer's hint fixes the one scenario it traced; it is a starting point, not the specification.

A finding with no behaviour behind it (a document, a name, dead code, a text) needs no new test.

This is what `revise-story` does with a written rule cited in human feedback (*A cited rule applies to the whole change*), applied to every finding.

**Some findings you cannot set aside alone**: a finding with a security consequence, a finding that a written rule of the project is broken, and a finding about a defect in the plan.

- **Feature-branch mode:** fix it, or list it as open (*Hand back*) for a person to rule on in the PR. A plan defect whose fix would change what the approved plan settled is listed as open rather than fixed.
- **Direct mode:** there is no PR for a person to rule in, so the call is yours, and nothing is left open. Fix it — a plan defect included, correcting the plan file — unless it is plainly wrong because it misreads the code; then reject it and give the reason in the review sections.

**A finding you cannot fix on your own** needs something outside your reach: a credential, a change outside the repository, infrastructure that does not exist, access you do not have. In either mode, file it as a task with `tasks create`, labelled `needs-human` so that no factory session claims it, its body saying what is needed, naming this story, the rule, where it is broken and the scenario. Then decide whether it **blocks** this story: it does when shipping without its fix would leave the default branch worse — a security hole, broken behaviour, data loss, failing tests. A security finding you cannot fix always blocks. One that only keeps the change from being useful yet (a key nobody has set) does not: the change goes ahead, and the finding is listed under *Review findings not fixed* with the task's key. Where the project does not let the factory create work items, describe what is needed where the task's body would have said it — in the blocked note (`implement-next`, *Commit, push, and update the issue*) when it blocks, under *Review findings not fixed* when it does not.

**Every finding not fixed is recorded where the human reviewer reads it** — the review sections (*Hand back*), with its severity and the reason — whether rejected, deferred or pre-existing. Your report to the session is not enough: a person rules on these, and a rejection they cannot see they have to rediscover.

- **Deferred to a later story:** only a story that has not been started can take it — one in its initial or plan-approved status. Write nothing to it yet: a deferral is final only once the second review has had its chance to contest it and the change exists, so hand it back (*Hand back*) and the caller posts it when it pushes (`implement-next`, *Commit, push, and update the issue*). That story's planner and implementer read its thread before building. A finding with no unstarted story to take it is not deferred: it is open in this PR (in direct mode, fixed here).
- **Pre-existing problems** — in code the change relies on, not caused by it — are handled by the mode:
  - **Feature-branch mode:** file each as a task with `tasks create`, its body naming this story, the rule, where it is broken and the scenario. The project gates changes on people, and a person triages the backlog the way they review the PR.
  - **Direct mode:** fix it in place, as part of this change and the same way as any finding. The project gates on automation, not on people, and a fix nobody has to schedule is the one that happens. A problem too large to fix within this iteration is filed as a task instead.

  Where the project does not let the factory create work items (its `CLAUDE.md`/`AGENTS.md` or an override says so), a problem that would be filed is fixed in place if it fits this iteration, and otherwise left and listed. `fix-pipelines` creates none and always leaves and lists. An override can choose either way for either mode.

Update any documentation the change invalidates. Then run the project's tests; they must pass.

## 6. Run the second review

Only when the cold review is on. After the first review's findings are fixed and the tests pass, launch **one** more review — fresh agents that did not do the first pass, with the same brief, inputs, effort and form of findings, split by lens the same way when the first pass was — and give it, in addition:

- the full diff as it is now (the whole change, not the fixes alone),
- the first review's findings, each with what was fixed and where (files, functions, and the tests that failed before the fix, or why there is none), or why it was rejected, deferred or left as pre-existing.

It works in this order:

1. **Each fix.** Does it close the rule everywhere the change touches? Does it break anything around it: leaving and rejoining, reconnecting, undo, retries, a long session, an operation running at the same time? Does every test the fix added or changed still fail when the behaviour breaks, and does it start from the user's or caller's action rather than from a state set up by hand?
2. **Each finding not fixed.** It may contest a rejection, deferral or "pre-existing" whose reason does not hold. A contested finding is fixed, or listed as open (in direct mode, fixed, or rejected again with the reason).
3. **The parity table**, when the change has one.
4. **The rest of the change**, without re-reporting the findings already listed.

Its findings are fixed the same way, and the tests run again. There is no third review: whatever is still open goes under *Open review findings*.

## 7. Hand back

Hand the caller the **review sections**, which it puts in the PR description (in direct mode, the commit message body):

- at the top, under **Open review findings**: every review finding that needs a person's ruling — a security finding, a broken written rule or a plan defect that was not fixed, a contested rejection, anything the second review left open — each with its severity, the rule, where it is broken and why it is open;
- the parity table, when the change has one;
- under **Review findings not fixed**: every other finding that was not fixed — rejected, deferred (and to which story) or pre-existing (and the task filed for it, or why it was neither filed nor fixed) — each with its severity and the reason.

Leave out a heading that would be empty; in direct mode *Open review findings* always is. If a finding **blocks** the story, say so and hand back the `needs-human` tasks that block it: the caller then follows its blocked case instead of finishing. Hand back each deferral that is still standing, with the story it goes to and the note to post. Also hand back the pre-existing problems fixed in place, so the commit message can say what the change fixed beyond the issue, and whether the cold review was skipped and why.
