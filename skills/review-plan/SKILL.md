---
name: review-plan
description: Review a plan before it is put up for human review — hand plans/<KEY>.md to fresh reviewer agents (the cold review, on by default; with review_passes at 0 or a skip-review label the planner reviews it once itself) that check it against the issue and its designs, every claim it makes about the code and the frameworks it relies on, what it breaks, its tests and the project's written rules; correct the plan from the findings, and hand back the findings not fixed for the review request. Loaded by plan-next and revise-plan at their review step — not for direct use.
---

# Review the plan

The calling skill has written or revised `plans/<KEY>.md` and not yet published it. This skill reviews the plan and corrects it, so the person who reviews the plan reads one that has already been checked. Every defect a person finds costs a comment, a revision and another round of review; a defect found here costs an edit. This skill publishes and commits nothing: the caller publishes once it hands back.

The caller has read the config, claimed and read the issue, and supplies:

- the complete issue — acceptance criteria and other content fields, the parent, the attachments it downloaded and the designs it links — and the answers settled in its refinement thread;
- the plan file;
- the neighbours it read: the plans in flight (their keys and plan files), the branches in review, the next stories;
- whether the checkout is on the default branch and clean, or which branch and uncommitted changes it holds;
- anything its own skill adds — `revise-plan` adds the review feedback the revision addresses, and the review checks that each piece was addressed.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/review-plan.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## review-plan` section (the heading matched ignoring case and backticks), and `review-plan.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: that every plan is reviewed and nothing is published before the review's findings are all in ("skip the review" is ignored: who reviews is the `review_passes` setting's and the `skip-review` label's to choose), that every finding not fixed goes into the review sections, that planning implements nothing and commits nothing but the plan, and never writing a secret anywhere. An override may name the project's own plan review skill or checklists (*Run the review*). The calling skill has already read its own overrides; those for its review step apply here too, and where they conflict with `review-plan`'s, the caller's win.

## 1. Decide who reviews

The same setting that chooses who reviews code chooses who reviews a plan. A *cold review* — handing the plan to fresh agents — is the default; `review_passes: 0` in config turns it off for the project, and so does an older config's `deep_review: false` when `review_passes` is missing. Labels override the config per issue: `needs-review` forces the cold review on, `skip-review` forces it off, and `skip-review` wins if an issue carries both. With neither key, the cold review is **on**.

The setting chooses *who* reviews, never *whether*. With the cold review off, review the plan yourself with the same brief, the same form of findings and the same rules for fixing them, and say in your report that the cold review was skipped and which setting or label skipped it. If the environment cannot run a separate agent at all (launching one fails), do the same and say so: that is a capability the environment lacks, not a configuration choice. Agents that only run in the background are not that case; see *Wait for the findings*.

**When it is on, hand the review to fresh agents, not to yourself.** You know why the plan says what it says, so you read it as you meant it; an agent seeing it cold reads what it says, and checks it.

There is one pass, however many `review_passes` gives code. The person who reviews the plan is the next one.

## 2. Run the review

### The brief

The brief comes from this skill, not from you. You supply the inputs the caller gave you, and only these, plus the paths of the project's conventions: every `CLAUDE.md`/`AGENTS.md` from the root down to each folder the plan changes, the style and testing guides they point to, and the project's review checklists for those areas.

Add nothing of your own: not your reasoning for the plan's choices (its **Choices** section is what is being tested), not a list of what to look for or where the risk is, not a word cap or a request for brevity, and never a split of the plan by platform, folder or layer.

**The project's own review comes first.** If the project has its own plan review skill or checklists — named in its `CLAUDE.md`/`AGENTS.md` or in an override — the review *is* that skill, or those checklists, run on this plan: the reviewing part of the skill, not steps that fetch a pull request or post comments. The lenses below cover only what the project's own review does not. Everything else in this skill applies around it. A project's code review checklists are not a plan review, but they are written rules for the code the plan describes: the *Conventions* lens reads them.

**Otherwise, these lenses**, each over the whole plan:

- **Requirements** — every acceptance criterion, content field, answer in the thread and deferred review finding is covered, and the decisions already made above the story — in its parent, or in the overview of the feature's design (agreed rules, answered questions) — are carried into the plan. When the issue links a design or attaches a mockup, the reviewer opens it itself and checks the plan against it: the screens and states, the texts, the sizes, the icons, the layout for each screen size. Where the plan departs from the design, or the design has nothing for a case the plan builds, the plan says so.
- **Claims** — every statement the plan makes about the code is checked against the code it will change (the default branch, or the branch of a story it depends on, never uncommitted work in the checkout): that a file, function, line or component is what the plan says, who imports or calls it, what it renders, returns or stores. Every assumption about the other side of a boundary — a framework, a library, the browser, assistive technology, a test tool, an API, another service — is checked against that side's code or documented behaviour, not against what the plan expects of it.
- **What it breaks** — everything that consumes what the plan changes: callers, the other platforms, the tests that drive it (unit tests, end-to-end tests and their page objects), clients already deployed. Each is in **Files to Change**, or the plan says why it need not change. When the plan rewrites or deletes tests, every case they cover that still applies is kept.
- **Design** — the hostile scenarios on every stateful path: the same user on two devices, every async call failing, two operations overlapping, data refreshed in the background, leaving and coming back, a long session. Code that already does what the plan adds, which the plan should reuse rather than copy. The cost of every new request, message, query or loop at the scale the issue implies. Nothing the issue does not need, and **Choices** weighs the alternatives that were really open.
- **Security and abuse** — who may call each entry point the plan adds and how that is checked; what a caller can forge.
- **Tests** — the planned tests follow the project's written testing rules, each would fail if its behaviour broke, none re-tests a library or another component, and every rule the change must keep has one.
- **Conventions** — every written rule of the project, checked on every file the plan changes or adds: where code lives, how it is named, what it may import.
- **Neighbours** — every file the plan shares with a plan in flight or a branch in review is named, the plan builds on that change rather than around it, the story is on the `**Depends on:**` line, and the plan does not take over the other story's work.
- **Executable** — another agent could implement it with nothing but the repository and the plan: concrete files and functions, sections that agree with one another and with the **Parity** table, nothing left "to be checked", and every open question with the default the implementer takes.

**Scope: the plan, and what it relies on.** The reviewer reads the code, designs, documents and third-party components the plan names or depends on, from their source. A problem in existing code that the plan does not cause is reported only when the plan relies on it, and marked as outside the plan.

### The form of a finding

For each finding the reviewer gives:

- the rule that must hold — for a written rule of the project, where it is written;
- where the plan breaks it — the section, and the line of the plan;
- the evidence: the file and line of the code, the node of the design or the documentation the plan contradicts;
- what goes wrong when the plan is implemented as written;
- its severity: **blocking** when implementing the plan as written produces a defect, breaks a written rule or misses a requirement, otherwise a **suggestion**. A finding with a security consequence is always blocking.

A suggested fix is optional and labelled as a hint. The reviewer also reports which convention files, designs and code it read. It reads them from the checkout and the remote as they are now, not from a copy in its context.

### Effort and size

Ask for high effort explicitly for every review agent: an agent runs at its default effort unless the instructions launching it ask for more. For a large plan — several areas of the codebase, or several platforms — split the review by lens, one reviewer per lens (or group of lenses), each over the whole plan. Never split it by platform or folder: a reviewer that sees one side cannot see the other side of a rule.

## 3. Wait for the findings

The plan is not published while a review is outstanding: findings that land after the plan went up for review are comments the person reviewing it has to make again. Ask for the form that hands you the findings before you continue. Where agents only run in the background, wait for their reports in short steps: a sleep of about ten seconds per call, checking after each one whether they have arrived. A report reaches you only between calls, so never block in one long command, and never end your turn: a subagent whose turn ends has finished, and the reports reach no one. With more than one reviewer, launch them together and await all of them.

## 4. Fix the findings

The reviewer works without your context and will sometimes be wrong: a finding that misreads the code or the design is not a defect, and neither is a suggestion that only prefers a different design than the one the issue or its thread settled. A finding that the plan's design *causes* a defect is not rejected because the plan chose that design.

**A finding is a broken rule, not a sentence to patch.** Group the findings by cause — the same rule broken in several places is one group — and for each:

1. State the rule in a sentence.
2. Apply it to the whole plan, not only the place named: every section that describes the same thing (**Summary**, **Files to Change**, **Risks / Edge Cases**, **Parity**, the planned tests), every platform and every other place the plan builds the same behaviour.
3. Fix the cause. The reviewer's hint fixes the one place it traced; it is a starting point, not the specification. Check the code or the design yourself before you write what it does.

Edit the plan in place and keep its sections (`plan-next`, *Write the plan*). It must still stand on its own: give the reasons in the plan's own terms, never "as the review found". When **Files to Change** changed, check it for overlaps again (`plan-next`, *Write the plan*).

**A finding only a person can settle** — a product choice the issue and its thread leave open, a design that has nothing for a case, a decision outside the project — is not guessed at silently. The plan takes the default the issue, the thread or the design make most likely, says so under **Risks / Edge Cases** as a question for the plan's reviewer, and the finding is listed as open (*Hand back*).

Every finding not fixed — rejected, or open — is recorded where the plan's reviewer reads it (*Hand back*), with the reason. Your report to the session is not enough: a rejection the reviewer cannot see is one they have to rediscover.

## 5. Hand back

Hand the caller the **review sections**, which it posts with the request for review:

- **Open plan review findings**: every finding that needs a person's ruling, each with its severity, the rule, where the plan breaks it and the question it puts to the reviewer;
- **Plan review findings not fixed**: every finding rejected, each with its severity and the reason.

Leave out a heading that would be empty, and always add one line saying how many findings the review raised and how many were fixed, and whether the cold review ran or was skipped and why — so a person can tell a clean review from a missed one.
