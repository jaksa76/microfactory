---
name: review-code
description: Run one review pass over an implementation's uncommitted change — run the project's mechanical checks, hand the whole change to fresh reviewer agents (a cold review) or, for a shallow review, review it yourself with the same brief, and hand back the findings. Fixes none of them and does not decide how many passes run; the calling skill's review step does both. Loaded by implement-next, revise-story, implement-alternatives and fix-pipelines when they review a change — not for direct use.
---

# Review the code

The calling skill has built and verified a change and not yet committed it. This skill runs **one review pass** over that change and hands back the findings. It fixes no finding, commits nothing, and does not decide whether another pass follows: that is the caller's (*Review the code* in the shared file `build-change.md`).

The caller has read the config, claimed and read the issue (`fix-pipelines` has no issue, and supplies the evidence of the failure in its place), and supplies:

- the complete issue (acceptance criteria and the attachments it downloaded included) and the answers settled in its refinement thread,
- `plans/<KEY>.md`, or that there is none — `implement-alternatives` gives the alternative's description in its place,
- the full diff of the change (`revise-story`: the branch's full diff against the default branch),
- the parity table, when the change has one (`build-change.md`, *Implement*),
- which review to run: **cold**, by fresh agents, or **shallow**, by the session that wrote the change,
- the findings of the earlier passes and what became of each, when there were any,
- anything its own skill adds — `revise-story` adds the review feedback, and every pass checks that each item was addressed.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/review-code.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## review-code` section (the heading matched ignoring case and backticks), and `review-code.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: that the pass runs over the whole change, by the reviewers the caller asked for ("skip the review" is ignored: how many cold reviews run, if any, is the `review_passes` setting's and the review labels' to choose), that every finding is handed back, and never writing a secret anywhere. An override may name the project's own review skill or checklists (*Run the review*). The calling skill has already read its own overrides; those for its *Review the code* step apply here too, and where they conflict with `review-code`'s, the caller's win.

## 1. Run the mechanical checks

Before anyone reads the diff, run the checks the project's documentation names for changed code — linters, analyzers, format checks, scripts that check written rules over a diff — and fix what they find. A rule a script can check should not cost a reviewer's attention, and a reviewer hunting logic bugs in a large diff does not scan every file for it. Name in the report, and tell the reviewers, any check that could not run here.

## 2. Run the review

**A cold review goes to fresh agents, not to yourself** — agents that wrote none of the change and did no earlier pass. You know why every line is there, so you read the diff as you intended it rather than as it is written; an agent seeing it cold does not.

**A shallow review you do yourself**, with the same brief and the same form of findings, over the whole change. What is skipped is the independent reader, not the review.

If a cold review was asked for and the environment cannot run a separate agent at all (launching one fails), do a shallow one and hand that fact back: it is a capability the environment lacks, not a configuration choice. Agents that only run in the background are not that case; see *Wait for the findings*.

### The brief

The brief comes from this skill, not from you. You supply the inputs the caller gave you, and only these, plus the paths of the project's conventions: every `CLAUDE.md`/`AGENTS.md` from the root down to each folder the change touches, the style guides they point to, and the project's review checklists for the areas the change touches.

Add nothing of your own: not your reasoning for the choices you made (that is the part being tested), not a list of what to look for or where the risk is (it points the reviewer at what you already suspected and away from what you missed), not a word cap or a request for brevity, not "review only this diff", and never a split of the change by platform, folder or layer.

**The project's own review comes first.** If the project has its own code-review skill or review checklists — named in its `CLAUDE.md`/`AGENTS.md` or in an override — the review *is* that skill, or those checklists, run on this change: the reviewing part of the skill on the local diff, not steps that fetch a pull request or post comments. The lenses below cover only what the project's own review does not. Everything else in this skill applies around it: the inputs, the scope, the form of a finding, the parity walk, the earlier findings and the effort.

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

**Earlier findings.** Every pass reviews the whole change with this same brief; a later pass is not a check of the fixes alone. When there were earlier passes, write their findings to a file outside the checkout, each with what was fixed and where (files, functions, and the tests that failed before the fix, or why there is none), or why it was rejected, deferred, left as pre-existing or left open. Give the reviewer the file's path, to open only once it has reviewed the change, so that the earlier findings do not steer its reading. Then it goes through them:

- **Each fix.** Does it close the rule everywhere the change touches? Does it break anything around it: leaving and rejoining, reconnecting, undo, retries, a long session, an operation running at the same time? Does every test the fix added or changed still fail when the behaviour breaks, and does it start from the user's or caller's action rather than from a state set up by hand?
- **Each finding not fixed.** It may contest a rejection, deferral or "pre-existing" whose reason does not hold; that is a finding, marked as contesting the earlier one.
- **Its own findings.** It drops those already listed, unless the fix did not close them or it contests what became of them.

### The form of a finding

For each finding the reviewer gives:

- the rule that must hold;
- where it is broken — file and line, marked when outside the diff;
- a scenario that shows it;
- its severity, by impact. A finding with a security consequence is never a nit, whatever else it is about. A broken written rule of the project is reported as broken, naming the rule and where it is written — never with a way around it such as "or note it in the plan".

A suggested fix is optional and labelled as a hint. The reviewer also reports which convention files and checklists it actually read. It reads them from the checkout as it is now — not from a copy in its context, which may come from a stale checkout.

### Effort and size

Ask for high effort explicitly for every review agent: an agent runs at its default effort unless the instructions launching it ask for more. For a large change — thousands of changed lines, or several areas of the codebase — split the review by lens, one reviewer per lens (or group of lenses), each over the whole change. Never split it by platform or folder: a reviewer that sees one side cannot see the other side of a rule.

## 3. Wait for the findings

Hand back only once every reviewer has reported: the caller fixes and commits on what you return, and a reviewer still reading while the push goes out has produced a post-mortem, not a review. Ask for the form that hands you the findings before you continue. Where agents only run in the background, wait for their reports in short steps: a sleep of about ten seconds per call, checking after each one whether they have arrived. A report reaches you only between calls, so never block in one long command, and never end your turn: a subagent whose turn ends has finished, and the reports reach no one. If you use more than one reviewer, launch them together and await all of them.

## 4. Hand back

Hand the caller every finding, in the form above — the ones you think are wrong included, since judging them is the caller's step — or say that the pass found nothing. Add which checks could not run, what the mechanical checks made you fix, which convention files and checklists the reviewers read, and whether the pass was cold or shallow; when it was shallow although a cold one was asked for, why.
