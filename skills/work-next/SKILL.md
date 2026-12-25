---
name: work-next
description: Run one iteration of the microfactory loop — pick the most valuable next piece of work from a table of work types in priority order (revise an implementation sent back, with review feedback, or whose PR conflicts or fails CI, revise a plan, keep one plan in front of the reviewer, implement a story, plan ahead), and hand it to the skill that does it (implement-next, plan-next). Finishes work in flight before starting new work, respects the WIP limits and the stories' dependencies. Intended as the /loop target started by /microfactory:start; also used by plan-next and implement-next, restricted to their own work, when they run without an issue key.
---

# Work on the next thing

One iteration: choose the most valuable piece of work, hand it to the skill that does it, and stop. This skill decides **what** to work on. It plans, implements and revises nothing itself: `plan-next` and `implement-next` (and the skills they hand over to) do that work.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

## 2. Prepare the working tree

`git fetch origin`. When the checkout is on the default branch, also pull it (`git pull --no-rebase`), so that candidates read from the checkout — the TODO file on the `todo` backend, plan files — are current. A pull that fails because of local changes is not fatal: warn and continue. Never stash, reset or switch branches here; the skill that does the work prepares the checkout for it.

Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/work-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## work-next` section (the heading matched ignoring case and backticks), and `work-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that this skill only chooses and hands over and does no work itself, keeping the state of work only in the task backend, and never writing a secret anywhere. Rules about which work to take that a project wrote for `implement-next` or `plan-next` (under their *Claim an issue* step) apply here too, to the rows those skills do: read them the same way (`<skill>.md` and `general.md`'s `## <skill>` section); where they conflict with `work-next`'s own, `work-next`'s win.

## 3. Choose the work

Go down the table and take the **first row that has a candidate**. Within a row, candidates come in the order `tasks find` returns them (the backlog order, `order_by`), except where *Ordering* below says otherwise.

| # | Work | Candidates | Limit | Handed to |
|---|---|---|---|---|
| 1 | Revise an implementation | stories sent back from review; with `auto_revise_implementation: true`, stories in review with feedback; stories in review with a stuck PR (below) | none | `implement-next` |
| 2 | Revise a plan | plans sent back; with `auto_revise_plan: true`, plans awaiting review with feedback (below) | none | `plan-next` |
| 3 | Keep one plan in front of the reviewer | `tasks find planning`, only while `tasks count awaiting_plan_review` is 0 | `max_planned_ahead` | `plan-next` |
| 4 | Implement a story | `tasks find implementation`, without the stories of row 1 and those whose dependencies are not implemented (below) | `max_in_review` | `implement-next` |
| 5 | Plan ahead | `tasks find planning` | `max_planned_ahead` | `plan-next` |

**Row 1 — implementations to revise.**
- *Sent back:* the stories `tasks find implementation` returns that already have a feature branch. List the branches once (`git ls-remote --heads origin "feature/*"`) and match `feature/<KEY>` and `feature/<KEY>-<slug>`. A human moved them back to the status implementation starts from — after a review, or after doing the `needs-human` tasks a blocked story waited for — so they are taken whether or not `review-feedback` finds anything new; `implement-next` tells a revision from a resumed blocked story.
- *With feedback* (only with `auto_revise_implementation: true`; a missing key means false): list the stories in review with `tasks find implementation-review`, and check each with the `review-feedback` skill for `implementation <KEY>`. A story is a candidate when it has unaddressed feedback **and** its review round is over. A story whose round is still open is skipped, so a later iteration takes up all of its feedback at once. A story with no unaddressed feedback is left alone, unless its PR is stuck: its review is pending or approved, and merging is a human's call.
- *Stuck* (whatever `auto_revise_implementation` says, since getting a PR moving answers no reviewer): stories in review (`tasks find implementation-review`) with an open PR that cannot move forward, because it conflicts with the default branch or its CI fails. Leave a failure alone when the default branch fails the same way: it is not the PR's to fix. Leave an alternative alone when another alternative of its story is already merged: the reviewer has chosen. Look without changing the checkout.

**Row 2 — plans to revise.** The same split:
- *Sent back:* the stories `tasks find planning` returns that already have a plan on the branch plans are published to — the default branch unless a `plan-next` override names another (`git ls-tree --name-only origin/<branch> plans/`, matching `plans/<KEY>.md` or, on the `todo` backend, `plans/<KEY>-<slug>.md`). Plans are always read from there, never from the checkout, which may be on another branch.
- *With feedback* (only with `auto_revise_plan: true`; a missing key means false): `tasks find plan-review`, each checked with `review-feedback` for `plan <KEY>`, with the same round rule.

Rows 1 and 2 come first because the work is closer to done and a reviewer is waiting for the answer. An open PR keeps costing, too: it conflicts with each merge and re-runs CI. Neither row checks a WIP limit, because a story being revised is already counted in the queue the limit bounds.

**Row 3 — keep one plan in front of the reviewer.** When no plan is waiting for review, planning one now comes before implementing. While the factory implements, the reviewer then has the next plan to approve, instead of the factory finishing its queue and then waiting a whole review round for the next approval. One plan is enough. Rows 1–2 still go first.

**Row 4 — dependencies.** A story's dependencies are the keys on its plan's `**Depends on:**` line (in **Context** of its plan, read from the branch plans are published to). Check candidates in order and take the first whose dependencies are all **implemented**, judged by `tasks view <dependency>` and the branch list from row 1:
- `Done`, or closed in any other way: it has landed, or it is gone and holds nothing up;
- or in review on a feature branch, **when this story will be built on a feature branch too** (`feature_branches: true` or a `needs-branch` label, and no `skip-branch`): `implement-next` then builds it on top of that branch. A story going straight to the default branch cannot sit on unmerged work, so for it only `Done` counts.

A dependency with no implementation yet holds the story back. Its own place in the queue gets it implemented first. Waiting for merges instead of for implementations would make dependent stories go through review one at a time.

A story without a plan, or whose plan has no `Depends on` line, has no recorded dependencies.

**Rows 3, 4 and 5 — the WIP limits.** A limit applies only when its key is set; a missing key means no limit.
- `max_planned_ahead`: `tasks count awaiting_plan_review plan_approved` — plans a human has not reviewed yet, and approved plans nobody has implemented. Each one goes staler with every commit to the default branch. At or above the limit, rows 3 and 5 have no candidates.
- `max_in_review`: `tasks count in_review`. At or above the limit, row 4 has no candidates; row 1 still does, because reworking a story is what lets a review finish. The count is of `In Review` items whatever the branching mode, so in direct mode it only counts stories that got a branch through `needs-branch`.

The limits are soft. Concurrent sessions can each count N−1 and claim, overshooting by up to the number of sessions. That is accepted: do not re-count after claiming. The limits only gate choosing new work here; work on items already in a queue (revisions, keeping PRs mergeable, answering review comments) does not read them.

**Ordering.** In rows 1 and 2, a story that another candidate depends on — its key is on that candidate's `Depends on` line — comes first, whatever its place in the backlog. The stories built on it cannot merge until it does.

**Restricted runs.** When `implement-next` or `plan-next` runs without an issue key, it follows this skill restricted to its own rows: rows 1 and 4 for `implement-next`, rows 2, 3 and 5 for `plan-next`. The idle line then names only what stops those rows.

## 4. Hand over

Hand the chosen candidate to its skill — `implement-next` for rows 1 and 4, `plan-next` for rows 2, 3 and 5 — with its key, marked as chosen by `work-next`, and with how to claim it:

- **A candidate from `tasks find planning` or `tasks find implementation`** (rows 1 and 2 sent back, rows 3, 4 and 5): `claim <planning|implementation> among <key>`. This runs the claim protocol over a fresh `find`, so an item another session took while this one was choosing is no longer a candidate, and an empty result counts as a lost race.
- **A candidate in review, with feedback or a stuck PR** (rows 1 and 2): `tasks view <key>` first; if it is assigned or has left `In Review` / `Awaiting Plan Review`, that is a lost race. Otherwise `claim <planning|implementation> <key>`. For a stuck PR, say so and what is wrong with it, and whether there is feedback to address too: only with `auto_revise_implementation: true`, when it is unaddressed and its round is over.

In a restricted run, return the key to the calling skill, with what is said about it above; that skill claims it. Otherwise load the skill and follow it from its first step: it prepares the checkout, claims the key as above, and does the work, handing over in turn to `revise-story`, `revise-plan` or `implement-alternatives` where its own steps say so.

If the claim is lost to another worker, come back here and take the next candidate: the next one in the same row, then the rows below. A lost race never ends the iteration with nothing done. Nothing else brings the iteration back here. Once a claim succeeds, the work belongs to the skill that claimed it, which ends the iteration.

Handle **one piece of work per iteration**.

## 5. When there is no work

End the iteration with one line naming why, so that the people the factory is waiting for can see it:

```
No work: 2 plans awaiting review, 3 stories in review (max_in_review: 3), planning paused (max_planned_ahead: 5), TODO-12 waits for TODO-9.
```

Include only the parts that apply: the plans waiting in `Awaiting Plan Review`, the stories in `In Review`, each limit that stopped a row, the stories held back by a dependency with no implementation yet. With nothing waiting anywhere: `No work available.` The loop's cadence handles the waiting.

## Adding a work type

More kinds of work belong in this table: hotfixes, fixing the overnight test failures, refining stories, turning production signals into stories. A new work type is a row, placed by the first band it fits in this order:

1. **Production is broken** — nothing else the factory delivers matters while users are affected.
2. **Finish what is in flight** — rows 1–2: revisions, and getting a stuck PR moving.
3. **Keep the shared line green** — a red default branch or nightly run affects every PR and every person, so it goes before new work.
4. **Feed the human** — row 3.
5. **Start new work** — rows 4–5.
6. **Prepare future work** — work that only adds questions or backlog items runs when nothing above has a candidate.

Every row must be:

- **Found from external state.** Its candidates come from the backlog, git, the CI server or production signals, never from what an earlier iteration remembers. The loop is stateless, and concurrent sessions share nothing else. "The overnight run failed and no story covers it yet" is a trigger; "last checked six hours ago" is not, unless that time is read from somewhere outside the session.
- **Bounded.** A WIP limit, or a check like `refine-story`'s "asked is asked", so a row that always has candidates cannot crowd out the rows below it or flood the backlog.
- **Done by its own skill.** The row says which skill does the work; this skill only chooses and hands over.
