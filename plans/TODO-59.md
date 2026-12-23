# TODO-59: merge the loops into one, each iteration deciding the next activity

## Summary

Today a project runs two loops in two sessions: `plan-next` (plan a story, or revise a plan) and
`implement-next` (implement a story, or revise one sent back from review). This item replaces them
with one loop target, `work-next`, started by the one `start` command. Each iteration it picks
**one piece of work**, claims it and hands it to the skill that does that kind of work. It does not
plan or implement anything itself. The claim protocol, the `tasks` contract and the
review-before-commit rule stay as they are.

More kinds of work are coming: refining stories, fixing the overnight tests, monitoring production,
hotfixes. So `work-next` is built around a **table of work types** in priority order. Adding a type
means adding one row to the table and writing the skill that does the work; nothing else changes.

### Work types today

| # | Work type | Found in | Limit | Done by |
|---|---|---|---|---|
| 1 | Revise an implementation | sent back to `Plan Approved` with a feature branch; with `auto_revise_implementation`, `In Review` with unaddressed feedback whose round is over | none (already counted in review) | `implement-next` → `revise-story` |
| 2 | Revise a plan | sent back to the initial status with a `plans/<KEY>.md`; with `auto_revise_plan`, `Awaiting Plan Review` with unaddressed feedback whose round is over | none (already counted as planned) | `plan-next` → `revise-plan` |
| 3 | Keep one plan in front of the reviewer | `count awaiting_plan_review` is 0 and `tasks find planning` is not empty | `max_planned_ahead` | `plan-next` |
| 4 | Implement a story | `tasks find implementation`, dependencies first (below) | `max_in_review` | `implement-next` |
| 5 | Plan ahead | `tasks find planning` | `max_planned_ahead` | `plan-next` |

Each iteration takes the first row that has work. Within a row, the backlog order (`order_by`)
decides, except that a PR other PRs are stacked on comes first (below). If a claim is lost to
another session, try the next candidate in the row, then the next row, so a lost race never ends the
iteration with nothing done. With nothing to do, the iteration ends with a line naming what waits on
people:
`No work: 2 plans awaiting review, 3 PRs in review (max_in_review: 3), planning paused (max_planned_ahead: 5).`
An issue key given as an argument skips the table, as it does today. `current_sprint_only` narrows
every row through `tasks find`, as it already narrows both loops: with it set, the loop works on
the current sprint only and goes idle when that sprint has nothing left.

### The ordering rule, and where future types go

**Finish before you start, and keep the human reviewer fed but not flooded.** Work closer to done
goes first, because a reviewer is waiting and an open PR keeps costing CI runs and conflicts. A
human reviewer is the slowest step, so the loop always leaves one plan for them (row 3) while it
implements the last one. The WIP limits stop it from piling more on them.

Every row, existing or future, falls into one of these bands, in this order:

1. **Production is broken.** *(future: hotfixes, severe incidents from monitoring)* Above everything,
   because nothing else the factory delivers matters while users are affected.
2. **Finish what is in flight.** Rows 1–2. *(future: unblock a PR whose CI failed or that conflicts
   with the default branch, TODO-71; bring a stacked branch up to date after the PR below merges)*
3. **Keep the shared line green.** *(future: fix the overnight test failures)* A red default branch
   or nightly run affects every PR and every person, so it goes before new work.
4. **Feed the human.** Row 3.
5. **Start new work.** Rows 4–5.
6. **Prepare future work.** *(future: refine stories, turn monitoring signals into stories)* These
   only add questions or backlog items, so they run when nothing above has work. The example feature
   data below shows the factory idle about 72% of the time, which is plenty of room for them.

Two rules every work type must follow:

- **Discoverable from external state.** A type finds its candidates in the backlog, git, the CI
  server or production signals, never in memory of what an earlier iteration did. The loop is
  stateless, and concurrent sessions share nothing else. "The overnight run failed and no story
  covers it yet" is a valid trigger; "last checked six hours ago" is not, unless the time is read
  from somewhere external.
- **Bounded.** Either a WIP limit, or a dedup check like `refine-story`'s "asked is asked", so a
  type that always has candidates (monitoring, refinement) cannot crowd out the rows below it, or
  fill the backlog.

### Dependencies

- `plan-next` writes a `**Depends on:** <KEY>, <KEY>` line in **Context** whenever the plan builds
  on another story's plan or unmerged branch. Today it already says which story lands first, but
  only in prose under **Risks**.
- In row 4, a story whose dependency has **no implementation yet** is skipped, and the dependency
  is implemented first. A dependency that is **implemented and in review** does not block: the story
  is built on that branch, as implementers already do (see TODO-40's note), and as TODO-54 will make
  explicit. Waiting for the merge instead would make dependent stories go through review one after
  another. In the example feature that would have been six review cycles instead of one.
- In rows 1–2, and in the future "unblock a PR" row, a PR that other PRs are stacked on goes before
  backlog order. Every day it stays open, it holds up the stories above it.
- Planning is never blocked. `plan-next` already builds on plans in flight and branches in review.
  `implement-next`'s stale-plan check catches a plan whose base was revised later.
- A dependency that is closed without merging counts as gone, not pending. The idle line names
  stories skipped for a dependency, so a person can see the blockage.

## How a single loop would have fared on an example feature

Source: an analysis of where the time went on one feature of a client project. Six stories, one PR
each, Ready on 19 Nov and merged on 11–13 Dec. In that run one session ran the two
skills, and the main session did merges, retargets and conflict fixes by hand.

| Phase (per story) | Measured | With a single loop |
|---|---|---|
| Waiting to be planned | ~430 h; then each plan took 3–12 min (7 Dec) | **The one big gain, if the cause was that no planner was running.** A loop started with `start` plans as soon as stories are eligible and nothing is waiting for review: about 40 minutes for all six. The data does not say why planning began on 7 Dec. If the factory was simply set up then, nothing changes. |
| Plan review | ~40 h; all six approved at once on 9 Dec 11:19 | No change. This is human time. Row 3 makes no difference when the reviewer approves in one batch. |
| Waiting for implementation | 0.3–21 h; one story at a time; one waited overnight (no session ran 21:24–08:37) | No change. One session still implements serially. The overnight gap was the process, not the loop. |
| Implementation | 1.8 h average | No change |
| Waiting for review | 11–29 h; 64 of 69 comments on 10 Dec, 41 of them within two minutes | No change. Human time. `review_quiet_period` already batches the wave. |
| Rework | ~1 h average, done 10 Dec 17:04–23:53 | Same as row 1 today with `auto_revise_implementation` on. In the log, three other stories' revisions ran first (15:18–16:48); backlog order decides that. |
| After rework, to merge | 19–64 h (47 h average) | **No change unless the loop gets a new work type.** This time went to the stack (7 merges from below per story, about half with conflicts, 2 retargets each cancelling auto-complete), PRs that already conflicted with develop when opened (5 of 6, so no CI was queued), drafts, and required reviewers who never voted. The factory's part was done by hand in the main session. That is the "unblock a PR" row in band 2 (TODO-71, plus stack upkeep), and only a loop that decides between work types can schedule it. |
| Factory idle | ~72% of 9 Dec 11:30 – 13 Dec 13:40 (27 h working out of 98 h); 19 empty checks on 10–11 Dec | Unchanged with today's work types. Band 6 would use this time. |

So with only the four existing activities, a single loop would have changed the result only in the
first phase, and only if the planner simply wasn't running. Its value grows with the work types it
can schedule. The data points to "unblock a PR" as the next one: after rework, a story waited on
average 47 hours to merge, versus 1.8 hours of implementation.

The analysis also found defects that this item does not fix, but that tier 1 depends on:

- **review-feedback compared local time with UTC** and missed a reviewer's reply (45 h). Revising first is only as good as noticing the feedback. That needs fixing on its own.
- **A reply was read as the opposite of what it meant**: "Proceed with the follow-up" was taken as
  "keep it deferred" (19 h).
- **E2E tests were not run before review**: five threads asked for them, and the late runs found
  four defects. That is `implement-next` step 7's business, not the loop's.

### As built, where this plan said otherwise

Found by the cold review and the todo-backend runs:

- **Claiming.** `work-next` hands the key over with how to claim it: `claim … among <key>` for candidates from `find planning` / `find implementation`, which re-runs `find`, so an item another session took during the (possibly minutes-long) selection is no longer eligible; for a story in review, a fresh `view` before `claim <key>`. A plain keyed claim after a long selection would have let two sessions both pass verification on Jira and GitHub.
- **Dependencies.** Only the plan's `Depends on` line counts. `blocked by` links are dropped, because the `tasks` contract's linked items carry no link type and naming backends in a workflow skill breaks backend-agnosticism. A dependency in review counts as implemented only when the story itself goes on a feature branch, and `implement-next` step 4 now branches from that dependency's branch (PR still against the default branch, its body naming the story it builds on). A story going straight to the default branch waits for `Done`.
- **Ordering** in rows 1–2 uses `Depends on` only; the pairwise `merge-base --is-ancestor` check between branches was dropped as expensive for little gain.
- **Checkout.** `work-next` also pulls when on the default branch (the TODO file and plans must be current to choose), and `implement-next`, `revise-story` and `implement-alternatives` check the default branch out again after pushing a feature branch, so every iteration starts there and the todo backend's TODO file is read from the default branch. Plans are always read from the branch plans are published to, never from the checkout.
- **Selection overrides.** Rules a project wrote under `implement-next` / `plan-next`'s *Claim an issue* step are applied by `work-next` for those skills' rows.
- **Not done:** a report of stories revised three or more times. The tick report counts per work type only.
- **Scale-out advice** excludes the single-user `todo` backend.

## Context

- **Selection logic is duplicated today.** `plan-next` step 3 (*Plans to revise*, *Check the
  planning limit*) and `implement-next` step 3 (*Implementations to revise*, *Check the review
  limit*) each do "revisions first, then the WIP limit, then new work" for their own half. That
  logic moves into `work-next`. `plan-next` and `implement-next` keep only the work.
- **Each tick already runs in a fresh subagent** (`start` step 3), and skips if the previous one is
  still running. The interval only sets how fast the loop reacts when idle, so one interval suits
  activities of very different lengths: plans take minutes, implementations take hours.
- **The handover pattern exists.** `revise-story`, `revise-plan` and `implement-alternatives` are
  handed a claimed issue and skip their own claim step. `work-next` hands over to `plan-next` and
  `implement-next` the same way.
- **The two skills prepare the checkout differently.** `implement-next` pulls the default branch and
  switches branches. `plan-next` never switches branches and can commit from a dirty checkout. Each
  keeps its own step 2, which runs after the handover. `work-next` itself only runs `git fetch`.
- **What `work-next` reads**, stopping at the first row with work: `find implementation-review` and
  `find plan-review` (with a `review-feedback` check per candidate, only when the auto-revise
  settings are on), the three `count`s, `find implementation`, `find planning`, one
  `git ls-remote --heads origin "feature/*"` and one `git ls-tree origin/<default> plans/`. So a busy
  factory reads less than an idle one.

## Choices

**Chosen: a new skill, `work-next`, that owns selection; the existing skills keep the work.**

- `work-next` holds the work-type table, the bands, the WIP limits, dependency ordering and the idle
  line, all moved from `plan-next` and `implement-next` step 3.
- `plan-next` and `implement-next` keep a key argument. Handed an issue that is already claimed,
  they skip the claim and start at *Read the complete issue*. Without an argument, each one follows
  `work-next` restricted to its own rows (planning: 2, 3, 5; implementation: 1, 4), so existing
  `/loop … /microfactory:implement-next` setups keep working and the ordering stays in one place.
  The restriction is internal; `start` exposes no arguments.
- `start` takes no arguments and always runs `work-next`. `start-planning` is deleted.
- One interval, `loop_interval` (absent → `10m`). `implement_interval` and `plan_interval` are no
  longer read.

Alternatives considered:

- **Rank across modes instead of rows 3–5**: whichever of the planning and implementation heads
  ranks higher goes first. Every backend would need an ordering that compares across modes, which
  changes four backend docs and the `tasks` contract. The gain is planning a top-ranked story about
  one review cycle earlier. Rejected.
- **The dispatcher picks only the activity and calls the skills without a key**, leaving their
  selection in place. Every `review-feedback` check would run twice, and row 3 and the bands would
  have no place to live. Rejected.
- **Make `implement-next` the merged loop by having it fall back to planning.** Planning would then
  live inside an implementation skill, so one skill would have two jobs, and future work types would
  have nowhere natural to go. Rejected.
- **Wait for dependencies to merge** before implementing. Rejected on the example feature's evidence above:
  six review cycles one after another instead of one.

## Files to Change

| File | Change |
|---|---|
| `skills/work-next/SKILL.md` | **New.** Frontmatter: one iteration of the factory's loop, which picks the most valuable next piece of work from a table of work types (today: revise an implementation, revise a plan, plan, implement), claims it and hands it to the skill that does it; `/loop` target. Steps: 1 config, `tasks`, `git fetch`, `overrides` for `work-next`; 2 the bands and the two rules every work type follows; 3 the table; 4 dependencies and stacked-PR ordering; 5 claiming and race fall-through; 6 hand over; 7 the idle line. |
| `skills/implement-next/SKILL.md` | Step 3: *Handed a claimed issue* → skip to *Read the complete issue*; *No argument* → `work-next`, implementation rows only. Move *Check the review limit* and *Implementations to revise* to `work-next`. Frontmatter: selection now happens in `work-next`. |
| `skills/plan-next/SKILL.md` | Step 3 the same, with the planning rows. Move *Check the planning limit* and *Plans to revise*. Step 5: **Context** gets the `**Depends on:**` line. Frontmatter likewise. |
| `skills/start/SKILL.md` | Runs `work-next` at `loop_interval`. Tick report: `<work type> <KEY> <outcome>`, with session counts per work type and the idle reason. Remove the "planner in a second session" advice. |
| `skills/start-planning/SKILL.md` | **Delete.** |
| `skills/init-factory/SKILL.md` | Question 12 becomes one interval. Drop question 13 (the session's role). The config example gets `loop_interval` and loses the two old intervals. Step 6 runs `/microfactory:start`, with no second session. |
| `skills/work-next/SKILL.md`, `skills/customize/SKILL.md` | `work-next` carries its own **Project overrides** paragraph (how `customize` finds the skills that read overrides) and applies `plan-next`'s and `implement-next`'s *Claim an issue* overrides to their rows; `customize`'s borrowed-steps rule says so. Overrides that name the moved step titles must now target `work-next`. |
| `docs/ARCHITECTURE.md` | Layout and config. Replace "Planner and implementer sessions are intentionally separate" and the placement of *WIP limits* with a `work-next` section: the bands, the table, the two rules, dependencies. *Continuous operation and scaling*: scale out by opening identical sessions. |
| `CLAUDE.md`, `README.md` | Layout: add `work-next/`, remove `start-planning/`. README start instructions. |
| `.microfactory/config.yaml` (this repo) | `loop_interval` replaces the two old intervals. |

Not changed: `tasks` and the backend docs, the claim protocol, `revise-story`, `revise-plan`,
`review-feedback`, `implement-alternatives`. Failing CI is TODO-71, a separate item.

## Risks / Edge Cases

**Sprint log**

- Each session holds at most one story, in `Planning` or `In Progress`. The board shows fewer
  stories mid-flight than a planner and an implementer did.
- Planning now takes implementation iterations, so throughput per session falls slightly. In the example feature
  planning was 3–12 minutes per story, against 1.8 hours of implementation, so the cost is small.
  A team that ran two sessions should keep running two.
- Plans are written closer to when they are implemented, so fewer go stale.
- The session report becomes per work type, plus idle reasons. That is a clearer record of where
  the time went than two separate reports.

**CI server**

- Pushes per story are unchanged. Within one session, plan pushes and implementation pushes no
  longer overlap.
- Revising first, and later unblocking first, gets PRs merged sooner. Fewer open PRs means fewer CI
  re-runs each time one merges. In the example feature, 5 of 6 PRs conflicted with develop when they were
  opened, so no CI ran on them for hours. That is TODO-71's to fix.
- Plan commits go straight to the default branch and start its pipeline. That is not new, and
  whether to skip CI for `plans/**` is up to each project (an override or its CI config).
- Feedback checks call the repository host every tick, for every story in review: the same total
  as the two loops made, now from one session. `max_in_review` bounds it.

**Dependencies**

- `Depends on` lines exist only in plans written after this change. Older plans fall back to backlog
  order.
- Building on a branch in review brings the stack's costs: merges from the branch below, conflicts,
  retargets. In the example feature a stacked story took 7 merges from below and waited 18–63 hours for the PR below
  it. The loop does not remove those costs. The "unblock a PR" work type is what would work them
  off, and putting stacked-on PRs first keeps the bottom of the stack moving.

**Quality**

- Every iteration still runs in a fresh context. Plan approval, verification and cold review are
  unchanged. The loop changes the order of the work, not how it is done.
- A story caught in a long round of review back-and-forth can take every iteration, since revisions
  always win. That is intended, but the report should make visible a story revised three or more
  times.
- Revising first only works if feedback is noticed: the time-zone defect in `review-feedback` from
  the example feature has to be fixed (see above).
- The checkout alternates between planning (does not switch branches) and implementing (switches
  branches). That needs a checkout the factory owns, which is what the implementer already needs.

**Team**

- One command, `/microfactory:start`. To scale, open more of the same session. There are no roles to
  balance.
- Review load arrives interleaved and bounded: one plan always waiting, never more than the limits.
  A slow reviewer shows up as idle lines, not as a growing queue. In the example feature the idle lines would have
  named the plan review (40 h) and the PR reviews as the bottleneck.
- Teams that want a burst of planning lose the dedicated planner. `/loop … /microfactory:plan-next`
  still gives them one without a `start` argument.
- Overrides naming the moved step titles stop matching. Each skill's **Project overrides** paragraph reports them, and the
  release notes must say so.
