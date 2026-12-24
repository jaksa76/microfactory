# TODO-85: a dashboard for monitoring what microfactory instances are doing

## Summary

Today the only monitor is the issue board. It shows the state of the work, but not which workers are alive,
how far they are, or where stories spend their time.

Add an opt-in dashboard: a private Claude artifact (a hosted page with a small database). A new skill,
`/microfactory:dashboard`, sets it up once. From then on every worker writes its own state to the page's
database, and the open page updates itself. It answers, in this order:

1. Where is each story, and what is it waiting for?
2. What needs a person?
3. What comes next?
4. What is each worker doing, how far along is it, and how busy has it been?
5. Which stage is the bottleneck?
6. What do the review passes find?

The layout is settled: `plans/TODO-85-dashboard.html` is the prototype the user approved, with sample data.
Without a `dashboard` key in the config, nothing changes.

## Context

- **The loop** (`start`) is a dispatcher session. On each tick it launches a background subagent that runs one
  `work-next` iteration, and does nothing if the last one is still running. So the dispatcher is alive even
  while an iteration spends an hour in one step.
- **`work-next`** already works out what the page needs for *Up next* and for the idle reason: candidates,
  WIP counts, dependencies.
- **`build-change.md`** already has the steps worth reporting, the review passes and the full test run.
- **`review-code`** findings have a severity but no type.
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
| `workers/<p>--<user>--<host>--<folder>` | the iteration | `project, user, host, folder, session, skill, story, title, link, steps[], step, done, total, unit, doing, idle, startedAt, updatedAt, busy[]` |
| `heartbeats/<same id>` | the dispatcher | `session, seenAt, interval, online[]` |
| `stories/<p>--<key>` | the iteration working on the story, and the snapshot | `project, key, title, link, spans[], flag, passes[]` |
| `snapshots/<p>` | the end of a `work-next` iteration | `project, takenAt, counts{}, limits{}, needsYou[], upNext[]` |

- `busy` and `online` are lists of `{from, to}`. Drop those that ended over 24 hours ago on each write.
- `spans` is a list of `{stage, from, to, approximate}`, where `stage` is `planning`, `plan_review`, `queue`,
  `implementing`, `pr_review` or `blocked`. The current one has no `to`. A story sent back gets a new span of the
  same stage.
- `passes` is a list of `{n, kind, found: {<type>: count}, fixed, rejected, deferred, open}`.
- The worker and its heartbeat are separate documents because two agents write them at the same time.
- Writing an existing document needs its current version: read, change, write. On a conflict, read again and
  retry once. For `snapshots`, do not retry: another worker has just refreshed it.

**Access rules:** `read: view` and `write: admin` for all four collections. A colleague's worker therefore needs edit
access to the page. Without it, their stories still appear, but not their worker.

### What the page computes

- **State of a worker.** *Not responding* when `seenAt` is older than three intervals and at least 30 minutes.
  Otherwise *Idle* when `idle` is set, or what `skill` does.
- **Utilization** = busy time ÷ online time, both clipped to the last 24 hours. The current iteration counts from
  `startedAt` to `seenAt`, so a crashed worker stops being busy when it was last seen.
- **Bottleneck** = the stage with the highest median duration, over finished spans of the stories shown.
- **Needs you** = the snapshot's list, plus stories in progress whose worker is not responding. A story in
  progress that no worker reports is listed only when it has an assignee and no `blocked` span: "no worker
  is reporting on it". It may be a person's.
- **Timeline** = the last three days, at most the 15 most recent stories. Stories not updated for 14 days are
  deleted when a snapshot is taken. So are workers and heartbeats not seen for 24 hours.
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
- **End of a review pass:** add it to `passes`.
- **End of the iteration:** add the finished `busy` entry, clear the story, and set `idle` to `work-next`'s no-work
  line when there was none.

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
names its caller uses.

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

Start from `plans/TODO-85-dashboard.html` and keep its layout, colours, heading and worker cards. Replace the sample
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
- **`skills/shared/build-change.md`**: report its steps and passes; background tests in *Run the full tests*.
- **`skills/review-code/SKILL.md`**, *The form of a finding*: each finding gets one type: `correctness`, `security`,
  `limits`, `conventions`, `tests` or `simplicity`, matching the lenses.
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
3. Stories: `tasks history`, spans, the snapshot, the timeline and bottlenecks.
4. Review findings by pass.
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
| No work | *Idle* with the reason; the snapshot stays fresh |
| A story title containing `<img src=x onerror=alert(1)>` | shown as text |
| An override that removes a section, and one that changes the heading | the first applies; the second is ignored and reported |
| The skill is run again | the page changes, the data stays |

Look at the page in a browser at 360, 720 and 1280 px, in the light and dark themes. The prototype was only checked
by its generated text and by the user.

Test `tasks history` on each backend that is available, and report the others as not verified.

## Risks / Edge Cases

- **Project data on claude.ai.** Hence opt-in, with approval at setup. For a client project, ask the client first.
  In a shared page everyone sees every project, so each client gets its own page.
- **Agents forget to report.** A step can be out of date. The heartbeat does not depend on the iteration, so a
  forgotten report never makes a live worker look dead.
- **More tool calls and tokens.** About ten writes per story, one per tick, and one snapshot per iteration.
  Writing needs a read first.
- **An agent's clock.** Times must come from the system clock. Machines with wrong clocks show wrong durations.
- **The tools differ or are missing** in other clients, including Copilot and Codex. The factory works as before
  there.
- **Overlap with plans in flight.** TODO-80 and TODO-81 change `review-code` and `build-change.md`; TODO-71, TODO-83 and
  TODO-84 change `work-next`, `implement-next` and `revise-story`. Whichever lands second merges short added
  paragraphs. If TODO-80 lands first, count its refuted findings as rejected.
- **Written next to uncommitted changes:** `TODO.md`, which adds this story.
- **Questions for the reviewer**, with the default the implementer takes:
  1. One story, or four along the build order? Default: one, stopping at a finished step if it grows too large.
  2. Is "not responding" after three intervals and at least 30 minutes right? Default: yes, changeable by override.
  3. Should this wait for the five plans it overlaps with? Default: no.
