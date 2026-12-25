# TODO-85: a dashboard for monitoring what microfactory instances are doing

## Summary

Today the only monitor is the issue board. It shows the state of the work, but not which workers are alive,
how far they are, or where stories spend their time.

Add an opt-in dashboard: a private Claude artifact (a hosted page with a small database). A new skill,
`/microfactory:dashboard`, sets it up once. From then on every worker writes its own state to the page's
database, and the open page updates itself. It answers, in this order:

1. How fast is the factory? Time to implement, time from plan to final merge, stories per day, utilisation.
2. Where is each story, what is it waiting for, and where did its build time go?
3. When was nothing being built, and why?
4. What needs a person?
5. What comes next?
6. What is each worker doing, how far along is it, and how busy has it been?
7. Which stage is the bottleneck?
8. What does each review pass still find, and how serious is it?

`plans/TODO-85-dashboard.html` is the prototype, with sample data. Its content follows what the user chose after
comparing the first version with a hand-made report on a finished feature.
Without a `dashboard` key in the config, nothing changes.

## Context

- **The loop** (`start`) is a dispatcher session. On each tick it launches a background subagent that runs one
  `work-next` iteration, and does nothing if the last one is still running. So the dispatcher is alive even
  while an iteration spends an hour in one step.
- **`work-next`** already works out what the page needs for *Up next* and for the idle reason: candidates,
  WIP counts, dependencies.
- **`build-change.md`** already has the steps worth reporting, the review passes and the full test run.
- **`review-code`** findings have a severity, but no fixed scale for it.
- **`tasks`** gives an item's current status, but not when it got there.
- **On the `todo` backend** `[>]` means both In Progress and In Review, there are no assignees, and only one
  worker runs.

**Checked with the prototype**, from an interactive session:

- a session can write a row and then update it without republishing the page;
- the database keeps its data when the page is republished;
- `CLAUDE_CODE_SESSION_ID` is set in the shell.

**Not checked:** writing from an unattended loop, and from its subagents. See *Build order*, step 1.

**Other plans.** TODO-71, TODO-80, TODO-81, TODO-83 and TODO-84 change some of the same skills. This story only adds
paragraphs to them and needs none of them, so it has no `Depends on` line. See *Risks*.

## Choices

**Where the dashboard lives.** Chosen: a Claude artifact with its database.

| Alternative | Why not |
|---|---|
| Print it in the terminal | Sees only the backlog, not the other workers, and cannot be opened from a phone. |
| Republish the page on every change | Reloads it for the viewer each time, and workers would overwrite each other. |
| Heartbeat files, or a git ref | Files stay on one machine. A ref makes a commit every few minutes and still needs something to show it. |
| Comments on the issues | Clutters the threads `refine-story` and `review-feedback` read. |
| An OpenAI Site | Needs our own server code and a token on every machine. Its docs do not say whether outside scripts can write to it. Reconsider when the factory loops in Codex (TODO-37). |

**What identifies a worker.** Chosen: user + machine + checkout folder. Two loops cannot share a checkout, because
the skills switch branches in it, and the name survives a restart. A session id does not, so utilization
would start again from zero. The environment variable `MICROFACTORY_WORKER` replaces machine and folder,
for containers that get a new machine name each time.

**Who proves that a worker is alive.** Chosen: the dispatcher, on every tick. The alternative, an iteration
reporting while it works, fails in exactly the long steps where it matters.

**Shipping an HTML file.** The plugin is otherwise pure markdown. Chosen: ship the page as a template. Letting the
agent write it at setup would give every project a different page, and one that nobody tested.

**A progress bar shows position, not percentage.** Steps differ in length and can go backwards: a fix after the
full tests can lead to another review pass. A segment is partly filled only when something is counted.
Otherwise it is striped.

**How review findings are counted.** Chosen: by severity, per 1,000 added lines of production code. Counts per story
would need no line count, but large stories would dominate them. Types of finding say less about whether another
pass is worth its time, so they are not recorded.

**What stays out of the first version.** Fixes after human review (too demanding to measure), exact actions under
*Needs you* such as "approved, just merge it", and grouping by feature: the page is organised by story.

## Design

### Principles

- **Display only.** No skill reads the dashboard to choose or claim work. The backlog stays the source of truth
  for work.
- **Best effort.** A failed write never stops, delays or fails an iteration. Report it once per iteration and
  carry on. Never ask for a permission or a login from the loop.
- **Little data.** Keys, titles, links, times and counts. Never descriptions, code, finding texts, logs or
  secrets.

### Config

```yaml
dashboard: https://claude.ai/artifact/...   # optional: the page workers report to; absent = no dashboard
```

The link is not a secret: it opens only for people the page is shared with. Projects may use the same link; the
page then groups by project. Another kind of dashboard would be recognised by its link, so no type key is
needed.

### Data

All times are ISO 8601 in UTC, read from the system clock and never estimated. `<p>` is the project's id: the
config's `project`, or for `todo` the repository's `owner/name`. In document ids, replace every character other
than letters, digits, `-` and `_` with `-`.

| Document | Written by | Fields |
|---|---|---|
| `workers/<p>--<user>--<host>--<folder>` | the iteration | `project, user, host, folder, session, skill, story, title, link, steps[], step, done, total, unit, doing, idles[], startedAt, updatedAt, busy[]` |
| `heartbeats/<same id>` | the dispatcher | `session, seenAt, interval, online[]` |
| `stories/<p>--<key>` | the iteration working on the story, and the snapshot | `project, key, title, link, spans[], flag, phases[], testMinutes, lines, passes[]` |
| `snapshots/<p>` | the end of a `work-next` iteration | `project, takenAt, counts{}, limits{}, needsYou[], upNext[]` |

- `busy` and `online` are lists of `{from, to}`, and `idles` of `{from, to, reason}`. Drop entries that ended over 7 days
  ago on each write. The worker is idle when its last `idles` entry has no `to`.
- `spans` is a list of `{stage, from, to, approximate}`, where `stage` is `planning`, `plan_review`, `queue`,
  `implementing`, `pr_review` or `blocked`. The current one has no `to`. A story sent back gets a new span of the
  same stage.
- `phases` is a list of `{phase, from, to}` for the story's first implementation, where `phase` is `writing`, `review`,
  `fixes` or `final`. Reviews and fixes alternate, so each can occur several times.
- `testMinutes` is the time that implementation spent running tests, whichever phase they ran in.
- `lines` is the added lines of production code in the implementation: without tests, translations, documents and
  generated files.
- `passes` is a list of `{n, kind, must, should, suggestion, setAside}`. `setAside` counts the findings that were rejected,
  or that are not about this change (pre-existing); the other three leave them out.
- `phases`, `testMinutes`, `lines` and `passes` describe the first implementation only. `revise-story` and
  `implement-alternatives` do not write them.
- The worker and its heartbeat are separate documents because two agents write them at the same time.
- Writing an existing document needs its current version: read, change, write. On a conflict, read again and
  retry once. For `snapshots`, do not retry: another worker has just refreshed it.

**Access rules:** `read: view` and `write: admin` for all four collections. A colleague's worker therefore needs edit
access to the page. Without it, their stories still appear, but not their worker.

### What the page computes

- **State of a worker.** *Not responding* when `seenAt` is older than three intervals and at least 30 minutes.
  Otherwise *Idle* when it is idle, or what `skill` does.
- **The figures at the top** cover the last 7 days. Each says so when it has no data yet:
  - *Time to implement*: the **average** time from claiming a story to handing it over (its PR opened, or in direct
    mode its commit pushed), over the stories whose first implementation finished; and the share of it spent on
    tests.
  - *Plan to final merge*: the **median** time from the start of planning to the merge, waiting included, over the
    stories merged. Stories that were never planned are left out. In direct mode it ends at the push.
  - *Stories per day*: stories merged ÷ 7.
  - *Worker utilisation*: the busy time of all workers ÷ their online time.
- **Utilization** of a worker = busy time ÷ online time, both clipped to the last 7 days. The current iteration counts from
  `startedAt` to `seenAt`, so a crashed worker stops being busy when it was last seen.
- **Bottleneck** = the stage with the highest median duration, over finished spans of the stories shown.
- **Needs you** = the snapshot's list, plus stories in progress whose worker is not responding. A story in
  progress that no worker reports is listed only when it has an assignee and no `blocked` span: "no worker
  is reporting on it". It may be a person's.
- **Timeline** = the last three days, at most the 15 most recent stories. Stories not updated for 14 days are
  deleted when a snapshot is taken. So are workers and heartbeats not seen for 7 days; the page lists only workers
  seen in the last 24 hours, but the figures at the top count them all.
- **An opened story** shows its `phases` as four rows on a scale of their own (writing, reviews, fixes between reviews,
  after the last review), each with its total, and the time spent on tests. At three days wide a build is too short
  to show them in the story's row. A story with no `phases` cannot be opened.
- **The factory row**, first in the timeline, is filled while any story is being built: a `phases` entry or an
  `implementing` span, without the time after its worker was last seen. Opened, it lists the gaps longer than three
  intervals, longest first, each with its reason: the `idles` reason that covers most of the gap; else "planning" or
  the other work the workers were busy with; else "no worker online" when no `online` entry covers it.
- **Review findings** = for each pass, the findings of each severity per 1,000 `lines`, over the last 20 stories that
  have `passes`. The lines are those of the stories that had that pass. As many columns as the highest pass
  number. Below: how many stories ended on a clean pass, and how many findings were set aside. Beside it, a table
  with each story's counts.
- **Snapshot age** is shown, with a warning when it is older than three intervals.
- **Shared checkout.** Warn when a worker's `session` differs from its heartbeat's while both are fresh.
- **No data yet:** each section says so in one line. The template contains no sample data.

### The shared file: `skills/shared/report-progress.md`

It opens with the usual contract. The caller supplies the skill's name, its list of steps, the story when there is
one, and what has just happened. It hands back nothing. Overrides: `dashboard`'s apply.

- **When to skip:** no `dashboard` key, or no tool that writes to an artifact's database. Say the latter once
  per iteration.
- **Start of an iteration:** write the worker's row.
- **Start of a step:** set `step`, clear `done`, `total` and `unit`. Going back to an earlier step is allowed.
- **Something countable:** set `done`, `total` and `unit`, at most once a minute.
- **A story changes stage:** close its current span and open the next.
- **The build changes phase:** close the current `phases` entry and open the next. `writing` runs from the claim to the
  first review pass, `review` while a pass runs, `fixes` after a pass. When the passes are over and the full tests
  begin, rename the last `fixes` entry to `final`: only then is it known that no other pass follows. If the full
  tests do lead to another pass, carry on with `review`.
- **A test run ends:** add its duration to `testMinutes`, taken from the system clock before and after it.
- **A pass's findings are settled** (fixed, rejected or deferred): add the pass to `passes`. Not earlier, because only
  then is it known which were set aside.
- **The implementation is committed:** set `lines`, from `git diff --numstat` without the files that do not count.
- **End of the iteration:** add the finished `busy` entry, and clear the story. When there was no work, add an
  `idles` entry with `work-next`'s no-work line, or leave the open one as it is when the line has not changed. An
  iteration that finds work closes it. An iteration that found no work is not `busy` time.

It describes the operations ("write this document to the artifact's database") and names the tools only as
examples, because they differ between clients (`db_write` on the artifacts MCP server, `write_db` on the
built-in Artifact tool). They may have to be loaded first.

### Steps each skill reports

Each skill lists its own, in a **Progress** paragraph next to **Shared files**. No skill or shared file lists another's.

| Skill | Steps |
|---|---|
| `implement-next` | Claim, Settle the plan, Implement, Verify, Review, Full tests, Push |
| `revise-story` | Claim, Gather the feedback, Fix, Review, Full tests, Push |
| `implement-alternatives` | as `implement-next`, with "alternative 2 of 3" in `doing` |
| `plan-next` | Claim, Analyze, Write the plan, Review the plan, Publish |
| `revise-plan` | Claim, Gather the feedback, Revise, Review, Publish |
| `fix-pipelines` | none: only `doing` |

`build-change.md` reports the boundaries inside it (implement, verify, each review pass, full tests), using the step
names its caller uses, and the phases, test time, passes and lines above when `implement-next` is the caller.

### Live test counts

In *Run the full tests*, when a dashboard is configured, run the suite in the background with its output in a file
outside the checkout. Check it in short steps, as `review-code` waits for its reviewers, and report `done` and
`total` when the runner prints them. When it does not, report only the step. Take the result from the exit
code, never from the parsed counts. Without a dashboard, the tests run as they do now.

### When a story changed status: `tasks history <key>`

A worker sees its own steps, but not a person approving a plan or merging a PR. A new read-only subcommand returns
an item's status changes with their times, oldest first:

| Backend | Source |
|---|---|
| `github` | `gh api repos/<owner/repo>/issues/<N>/timeline --paginate`: `labeled`, `unlabeled`, `closed`, `reopened` |
| `azure-devops` | the work item's updates, through `az devops invoke` (area `wit`, resource `updates`): changes of `System.State` |
| `jira` | the changelog, if `acli` can return it; check with `--help` |
| `todo` | `git log` of the line's checkbox, so only as exact as the commits |

Where a backend cannot tell, it says so. The snapshot then uses the time it first saw the new status and marks the
span `approximate`; the page shows "about".

### The snapshot

At the end of each iteration, `work-next` writes it, unless the current one is less than five minutes old:

- `counts` and `limits` per stage, with `tasks count`;
- `needsYou`: plans in `Awaiting Plan Review`, stories in review, `**Blocked**` stories, open `needs-human`
  tasks. Each has what to do, a link and since when. A story in review whose feedback the factory will
  address itself is not listed;
- `upNext`: the first three candidates of the table, and stories held back, with the dependency;
- for each story whose status differs from its last span, the missing spans from `tasks history`.

A story's review ends when the last of its PRs was merged, read from the PR, not when someone moved the issue: people
move issues late, and *Plan to final merge* depends on it.

On `todo`, `[>]` counts as implementing while a worker reports that story, and as in review otherwise.

The snapshot is taken in a full `work-next` run. When `implement-next` or `plan-next` was started on its own, it
reports its worker and story only.

### The skill: `/microfactory:dashboard`

Interactive. It never runs in the loop.

1. **Read the config**, and the overrides `general.md` and `dashboard.md`, with the usual **Project overrides**
   paragraph.
2. **Say what will be stored on claude.ai** (story titles and links, user and machine names, times, counts) and
   get the user's approval before the first publication.
3. **Build the page** from `page.html` in the skill's folder, applied with the overrides, in a temporary folder.
4. **Create or update it.** With a `dashboard` key, update that page; its data is kept. Without one, create it,
   declare the database and its rules, and add the key to the config. Do not commit.
5. **Permissions.** Offer to allow the database read and write tools in the project's
   `.claude/settings.json`, so the loop does not stop at a prompt. Only with approval.
6. **Test it:** write a test document, read it back, delete it. Report the link, how to share it, and that
   workers report from their next start.

If artifacts are not available, say so and stop.

### Overrides

`.microfactory/overrides/dashboard.md` can add, remove, reorder and restyle sections, change the thresholds, and ask
workers to report extra figures (`extra: [{label, value}]` on a worker or story). Page changes appear when
the skill runs again.

No override can change:

- **the heading**: logo, name, copyright, and the links to codomain.io and the microfactory repository;
- that every value from the database is shown as text, never as markup;
- that no secret is written, and that the dashboard is never used to choose or claim work.

### The page

Start from `plans/TODO-85-dashboard.html` and keep its layout, colours, heading and worker cards. Each story stage, build phase and severity
has its own colour. Stories and the factory row open on click or from the keyboard and stay open when new data arrives. Replace the sample
arrays with subscriptions to the four collections, add the calculations and empty states above, and turn
story names into links when `link` starts with `https://`. Group by project only when there is more than one.

## Files to Change

- **`skills/dashboard/SKILL.md`** (new) and **`skills/dashboard/page.html`** (new): above.
- **`skills/shared/report-progress.md`** (new): above.
- **`skills/start/SKILL.md`**: in the `/loop` instruction, when the config has a `dashboard`, each tick first writes the
  heartbeat, also when the last subagent is still running. It extends the last `online` entry, or starts a new
  one after a gap of over three intervals. *Report* names the dashboard.
- **`skills/work-next/SKILL.md`**: the start and end of an iteration, the idle reason, the snapshot.
- **`skills/implement-next/SKILL.md`**, **`skills/revise-story/SKILL.md`**, **`skills/implement-alternatives/SKILL.md`**,
  **`skills/plan-next/SKILL.md`**, **`skills/revise-plan/SKILL.md`**, **`skills/fix-pipelines/SKILL.md`**: the **Progress**
  paragraph and `report-progress.md` in **Shared files**.
- **`skills/shared/build-change.md`**: report its steps, phases, test time, lines and passes; background tests in *Run the full tests*.
- **`skills/review-code/SKILL.md`**, *The form of a finding*: each finding gets one severity from a written scale.
  **Must-fix**: wrong behaviour for a user, a security consequence, an unmet criterion, or a test or check that is
  certain to fail. **Should-fix**: a broken written rule, a weak or missing test, or a document that is out of
  date. **Suggestion**: clarity only. A fault in behaviour is never less than must-fix, however rare. The
  sentence "never a nit" is reworded to match. What the severity means for fixing it does not change.
- **`skills/tasks/SKILL.md`** and the four backend docs: `history`.
- **`skills/init-factory/SKILL.md`**: the optional key in the sample config; step 6 mentions `/microfactory:dashboard`.
  No new interview question.
- **`skills/customize/SKILL.md`**, *The override format*, **Shared steps**: `dashboard`'s overrides apply to
  `report-progress.md`.
- **`CLAUDE.md`**: the layout, and "pure markdown, no scripts" now has one exception, the page.
- **`docs/ARCHITECTURE.md`**: config sample, `tasks` subcommands, *Overrides*, and *Continuous operation*, which says
  the board is the only monitor.
- **`README.md`**: a *Dashboard* section with what is stored where. "The board is your monitor" gets an exception.

Then grep for "monitor", "no daemon" and "pure markdown", and read each changed file end to end.

## Build order

1. **Test the assumption everything rests on, first.** In a scratch project with the `todo` backend, start the loop
   with `/microfactory:start` and have a subagent write to a test artifact with nobody answering prompts.
   Repeat with `claude -p`. If the loop cannot write even with the tools allowed, stop and block the story:
   the design does not work. If only `claude -p` cannot, document it and go on.
2. Workers: the page, the skill, `report-progress.md`, heartbeats.
3. Stories: `tasks history`, spans, phases, the snapshot, the timeline with the factory row, bottlenecks and the figures at the top.
4. Review findings by pass: the severity scale, `passes` and `lines`.
5. Live test counts.

Each step leaves something that works. If the story proves too large for one iteration, stop after a finished step
and file the rest as stories.

## Verification

Scratch project, `todo` backend, `loop_interval: 1m`, then a scratch GitHub repository with feature branches:

| Case | Expect |
|---|---|
| No `dashboard` key | no writes, no messages, tests run as before |
| One story planned, approved and implemented | spans match the real times; steps advance on the open page without a reload |
| A test suite that prints its progress | the count rises; the step is right when the runner prints none |
| An iteration longer than three intervals | the worker stays alive |
| The session is killed mid-story | *Not responding* after the threshold; the story is under *Needs you*; busy time stops |
| It is restarted in the same folder | the same worker, with its utilization kept |
| Two checkouts on one machine (GitHub) | two workers; no lost writes |
| Two sessions in one checkout | the warning |
| The write tool is denied or missing | one line in the report; the story is finished normally |
| No work | *Idle* with the reason; the snapshot stays fresh; the gap and its reason appear when the factory row is opened |
| A story with two or more review passes | the opened story's phases add up to its build time; the time after the last pass is under *After the last review*, not *Fixes between reviews* |
| One story with one pass and one with three | three columns; passes 2 and 3 are measured over the second story's lines only |
| A story sent back and revised | time to implement, phases and findings stay those of the first implementation |
| A PR merged a while before its issue is moved | the review ends at the merge |
| No story merged in the last 7 days | the figures at the top say so, no `NaN` |
| A story title containing `<img src=x onerror=alert(1)>` | shown as text |
| An override that removes a section, and one that changes the heading | the first applies; the second is ignored and reported |
| The skill is run again | the page changes, the data stays |

Look at the page in a browser at 360, 720 and 1280 px, in the light and dark themes. The prototype was rendered at
those widths, in both themes at 1280 px and in the light one below it.

Test `tasks history` on each backend that is available, and report the others as not verified.

## Risks / Edge Cases

- **Project data on claude.ai.** Hence opt-in, with approval at setup. For a client project, ask the client first.
  In a shared page everyone sees every project, so each client gets its own page.
- **Agents forget to report.** A step can be out of date. The heartbeat does not depend on the iteration, so a
  forgotten report never makes a live worker look dead.
- **Severities are the reviewers' own.** In the report, wrong behaviour was often labelled a suggestion, which makes the
  findings look milder than they are. The written scale helps, but nobody checks it.
- **Test time is approximate.** A command that both builds and tests counts as a whole.
- **More tool calls and tokens.** About twenty writes per story, one per tick, and one snapshot per iteration.
  Writing needs a read first.
- **An agent's clock.** Times must come from the system clock. Machines with wrong clocks show wrong durations.
- **The tools differ or are missing** in other clients, including Copilot and Codex. The factory works as before
  there.
- **Overlap with plans in flight.** TODO-80 and TODO-81 change `review-code` and `build-change.md`; TODO-71, TODO-83 and
  TODO-84 change `work-next`, `implement-next` and `revise-story`. Whichever lands second merges short added
  paragraphs. If TODO-80 lands first, count its refuted findings as set aside.
- **Questions for the reviewer**, with the default the implementer takes:
  1. One story, or four along the build order? Default: one, stopping at a finished step if it grows too large.
  2. Is "not responding" after three intervals and at least 30 minutes right? Default: yes, changeable by override.
  3. Should this wait for the five plans it overlaps with? Default: no.
