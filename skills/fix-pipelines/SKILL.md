---
name: fix-pipelines
description: Check the project's overnight pipelines (e2e tests, Sonar, performance tests and other scheduled checks) and fix the ones whose latest run failed — finds the pipelines from the repo and its documentation, investigates, fixes, tests, reviews, and pushes to the default branch or opens a PR, following the project's feature_branches setting. With the argument "--tasks" it fixes nothing and raises a backlog task per failed pipeline instead. Does nothing when it finds no pipelines or cannot read their results. Use when the user wants failing nightly or scheduled pipelines fixed or turned into tasks.
---

# Fix the overnight pipelines

One run: find the pipelines → read their latest results → fix what failed, or raise it as tasks → report.

- **No argument**: fix the failures. Creates no tasks.
- **`--tasks`**: raise a task per failed pipeline and stop there. Whoever implements the task does the investigation.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

If tracked files have uncommitted changes, report them and stop: they are somebody's work, and must not end up in a fix or be discarded with one. Otherwise check out the default branch and pull it (`git pull --no-rebase`).

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/fix-pipelines.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## fix-pipelines` section (the heading matched ignoring case and backticks), and `fix-pipelines.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Of `build-change.md`, that is *Review the code* only. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended), or when it would weaken what no override changes here: that the change is reviewed and nothing is committed or pushed before the review's findings are all in (`build-change.md`, *Review the code*), that `--tasks` changes no code and a run without it creates no tasks, and never writing a secret anywhere. This skill follows *Review the code* in `build-change.md`, where `implement-next`'s overrides also apply: read `implement-next`'s overrides the same way (`implement-next.md` and `general.md`'s `## implement-next` section) and apply them to that step; where they conflict with `fix-pipelines`'s, `fix-pipelines`'s win. The review pass reads its own (`review-code`).

**Shared files.** `build-change.md` below is in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read it now, before changing anything. If a shared file cannot be read, say so and stop; never carry on from memory. Without `--tasks` only: raising tasks does not use it.

## 2. Find the failures

The pipelines are the checks of the default branch that the repo (its CI configuration, a Sonar project file) or its documentation (`README`, `CLAUDE.md`/`AGENTS.md`, `docs/`) shows running on a schedule, plus e2e, Sonar and performance runs however they are started. Scheduled jobs that check nothing, such as backups or deployments, are not included. Don't guess at others, and don't ask for them to be configured. If there are none, say `No overnight pipelines found.` and stop.

Read each one's latest completed run on the default branch, with whatever access the project normally uses. Where results cannot be read, say so in one line and leave that pipeline alone; never ask for credentials. For an analysis such as Sonar, a failure is a failed quality gate, not every open issue.

Leave out a failure that is already being dealt with:

- a fix for it reached the default branch after the commit the failed run tested — the next run will tell;
- an open PR already addresses it, or a remote `fix/*` branch that is not merged and whose PR was not closed;
- an open task already covers it (`tasks list open`, from the `tasks` skill). Without `--tasks`, a backend that cannot be reached does not stop the run: skip this check and say so.

If nothing is left, say so in one line and stop.

## 3. Raise tasks

Only with the `--tasks` argument; the run ends after this step and the report.

Create one task per failed pipeline with the `tasks` skill's `create`, and only one, naming them all, where the results show several failing for the same reason (the same error, the same broken build). Don't investigate further; where they only might be related, create separate tasks and say so in each, so the implementer checks the others too. Name the pipeline and what failed in the title, so the next run recognises the task. Give the implementer a starting point: the pipeline, a link to the run, the commit it tested, and what failed (the tests, the gate condition, the metric). A failure that is visibly not about the project, such as an outage, needs no task. Label one `needs-human` when the results already show that an agent cannot fix it.

On the `todo` backend, commit and push the TODO file.

## 4. Fix the failures

Only without the `--tasks` argument. Investigate all the failures before fixing any: one cause often breaks several tests or pipelines, and gets one fix. Then take steps 2–6 for each cause, so each fix is a commit or PR of its own.

1. **Investigate.** Find the causes from the results, the code and what changed since the last good run, and reproduce the failures where this environment can. Group the failures by cause, across pipelines.
2. **Decide what it calls for.** That is your judgement, and it may be nothing. When the right answer is not yours to give, or you cannot find the cause, change nothing and put what you learned in the report.
3. **Pick the branch.** With `feature_branches: true`, create `fix/<short-name>` from the latest default branch; otherwise work on the default branch.
4. **Fix it**, following the project's conventions (every `CLAUDE.md`/`AGENTS.md` from the root down to the folders you touch). Run the tests your change affects, and the check that failed where it can run here: the failures this cause explains must be gone, and nothing new may fail. Failures from another cause don't hold this fix back.
5. **Review.** Follow *Review the code* in `build-change.md`: the review passes, fixing their findings, then the full tests, held to the bar of step 4. There is no story and no plan: the evidence of the failure (the run, its output, the commit it tested) takes the place of the issue, and your diagnosis goes with it as a claim for the reviewers to check. Unlike a story, this run creates no work items, defers nothing to other stories and leaves pre-existing problems unfixed: list those findings in the review sections.
6. **Commit and push**, once the review and the full tests are done. Name the cause and every pipeline and failed run it explains in the message.
   - **On a `fix/` branch**: push it and open a PR against the default branch, with the same explanation and the review sections (`build-change.md`, *Review sections*) in its description. On Azure Repos from Windows, send it as the Azure DevOps backend's *Multi-line text on Windows* says.
   - **On the default branch**: push it, with the review sections in the commit message.

If a fix cannot be finished (the tests don't meet that bar, the review found something that blocks it), push nothing for it: discard its changes, delete its local branch and report what you found. Check out the default branch again before the next cause and at the end.

## 5. Report

One line per pipeline: passing, fixed (commit or PR), task raised (key), already being dealt with, ignored and why, not fixed and what was found, or not readable. Say which fixes could not be verified here, so the next overnight run has to confirm them.
