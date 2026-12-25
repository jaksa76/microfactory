# Architecture

How the parts of the factory fit together, and what else a change to one of them affects. What a skill does, and why, is in the skill itself; the repository layout is in `CLAUDE.md`; settings and labels are explained for users in the README.

## Overview

The factory is a Claude Code skills plugin: markdown instructions, no scripts and no coordinator process. Sessions pull work: each one looks in the task backend for eligible work, claims a story, does the work in its checkout, pushes, and updates the story.

```
[Task backend: jira | github | azure-devops | todo]
   ^v  find, claim, comment, transition
[Claude Code sessions running /loop work-next]
   v   push code and plans
[Git]
```

Every session runs the same loop, so scaling out is opening more sessions. Sessions share nothing but the backend and git.

## The workflow

```
idea -> [refine] -> [plan -> plan review] -> implement -> [PR review] -> done
                      ^________| sent back      ^____________| sent back
```

A story may first be refined, by asking its open product questions, and planned. A person reviews the plan and either approves it, which makes the story ready to implement, or sends it back to be revised. The implementation then goes straight to done, or to a PR that a person merges or sends back to be revised.

Only implementing always happens. The steps in brackets depend on the project's settings, and most can be changed per story with a label:

| Variant | Chosen by | What changes |
|---|---|---|
| Refined first | `needs-refinement` | `refine-story` asks questions on the story; planning and implementing read the answers |
| Planned first | `plan_by_default`, `needs-plan` / `skip-plan` | a person approves the plan before anything is built |
| Self-planned | `auto_plan` | the implementer writes a plan and doesn't wait for approval |
| Feature branch | `feature_branches`, `needs-branch` / `skip-branch` | ends in a PR and In Review; otherwise ("direct mode") it is pushed to the default branch and goes to Done |
| Alternatives | `make-alternatives` | two or three branches and PRs, and a person picks one |
| Automatic revision | `auto_revise_plan`, `auto_revise_implementation` | comments trigger a revision without the story being sent back |
| Blocked | a problem the factory can't fix | the work waits on its branch until a person does the `needs-human` tasks and sends the story back |

### Statuses

Status names are logical; `tasks` maps them to what the backend has.

| Status | Moved there by | Picked up by |
|---|---|---|
| initial | whoever creates it; a person sending a plan back | `plan-next`, or `implement-next` when it needs no plan |
| Planning | `tasks claim planning` | the session that claimed it |
| Awaiting Plan Review | `plan-next`, `revise-plan` | a person; `work-next` with `auto_revise_plan` |
| Plan Approved | a person, approving a plan or sending an implementation back | `implement-next` |
| In Progress | `tasks claim implementation` | the session that claimed it; a person when it is blocked |
| In Review | `implement-next`, `revise-story`, `implement-alternatives` | a person; `work-next` for a stuck PR, or with `auto_revise_implementation` |
| Done | `implement-next` in direct mode; in feature-branch mode no skill does it | |

Moving a story to a review status unassigns it: unassigned there means it waits on a person. A story sent back is recognised by what already exists, its plan file or its feature branch, not by a status of its own.

## Who calls whom

```
start -> /loop -> work-next             chooses the work, does none
                    |- plan-next                    a new plan
                    |    '- revise-plan             a plan sent back
                    |- implement-next               a new implementation
                    |    |- revise-story            sent back, or its PR is stuck
                    |    '- implement-alternatives  labelled make-alternatives
```

Each iteration of the loop runs `work-next`, which hands one story to `plan-next` or `implement-next`. Those do the work themselves, or hand the story on to the skill for its special case.

- `work-next` hands over a key and the skill it picked claims the story. The dependency also runs the other way: without a key, `plan-next` and `implement-next` load `work-next`, restricted to their own rows.
- `revise-plan`, `revise-story` and `implement-alternatives` are always entered through `plan-next` or `implement-next`, which have already claimed and read the story.
- `review-feedback` is used by `work-next` to decide whether to revise, and by `revise-plan` and `revise-story` to collect what to fix.
- `review-plan` is used by `plan-next` and `revise-plan`; `review-code` by everything that follows *Review the code* in `build-change.md`.
- `tasks` is the only skill that talks to the backend. It loads one file from `backends/`, and the workflow skills never enumerate backends; `init-factory` does, to ask which one to set up.

Outside the loop:

- `init-factory` writes the config, runs `tasks setup` and calls `start`. `customize` edits the override files, and reads the other skills to check them.
- `refine-story` is a `/loop` target of its own. `breakdown-feature`, `find-improvements` (which runs the four `find-*` finders) and `fix-pipelines` are run by a person. All but the finders use `tasks`.

### Shared files

Steps that several skills follow live in `skills/shared/`. Changing one changes all its followers.

| File | Followed by | Overrides that also apply |
|---|---|---|
| `read-story.md` | `plan-next`, `implement-next`; `revise-plan` and `revise-story` to weigh feedback | `plan-next` |
| `analyze-change.md` | `plan-next`, `revise-plan`; `implement-next` and `implement-alternatives` when there is no plan | `plan-next` |
| `write-plan.md` | `plan-next`, `revise-plan`, `review-plan`; `implement-next` with `auto_plan` | `plan-next` |
| `publish-plan.md` | `plan-next`, `revise-plan` | `plan-next` |
| `build-change.md` | `implement-next`, `revise-story`, `implement-alternatives`; `fix-pipelines` for *Review the code* only | `implement-next` |
| `record-lessons.md` | `implement-next`, `revise-story`, `implement-alternatives` | `implement-next` |

## Where things go

Each skill has one job. These boundaries say which one an addition belongs to:

| Responsibility | Where | Not its job |
|---|---|---|
| Choosing what to work on next: order, limits, dependencies | `work-next` | doing any of the work |
| Taking one story through a stage: claim, branch, commit, push, status | `plan-next`, `implement-next` | choosing the story; the special cases below |
| A special case of a stage | `revise-plan`, `revise-story`, `implement-alternatives` | claiming: the stage's skill has done it |
| How a story is read, analyzed, planned, built, or learned from | `shared/` | claiming, pushing code, changing the status (`publish-plan.md` does publish the plan) |
| What a review looks for | `review-code`, `review-plan` | how many code reviews run and what happens to their findings (`build-change.md`); publishing |
| What counts as unanswered feedback | `review-feedback` | acting on it |
| Which stories are eligible, how claiming works, what a status means | `tasks` | deciding what to do with a story |
| The commands of one backend | `tasks/backends/<backend>.md` | rules that hold for every backend (`tasks`) |
| Finding improvements in one area | a `find-*` finder | creating tasks (`find-improvements`) |
| Turning something into stories | `breakdown-feature`, `find-improvements`, `fix-pipelines --tasks` | claiming or starting them |
| Asking product questions about a story | `refine-story` | answering them, or editing the story |
| Asking the user for settings | `init-factory` | project instructions (`customize`) |

For something new:

- **A new kind of work for the loop** is a skill of its own and a row in `work-next`, which says where the row goes and what it must satisfy.
- **A new variant of planning or implementing** is a skill its stage hands over to when it replaces most of the steps, and a condition in the existing step when it changes one.
- **A step that a second skill needs** moves to `shared/`.
- **A new backend** is one file in `tasks/backends/`, a line in the table in `tasks`, and an option with its settings in `init-factory`. The workflow skills don't change.
- **A choice between projects** is a config key when it is a value or an on/off, with a label when it also varies per story. Anything only one project wants is an override in that project.

## Contracts between skills

What one skill writes and another looks for. Changing the form of any of these means changing both sides.

| Contract | Written by | Read by |
|---|---|---|
| `plans/<KEY>.md` on the branch plans are published to | `write-plan.md`, `publish-plan.md` | `work-next`, `plan-next`, `implement-next`, `implement-alternatives`, `review-feedback` |
| `**Depends on:**` line in a plan | `write-plan.md` | `work-next` (order), `implement-next` (which branch to build on) |
| `feature/<KEY>`, `feature/<KEY>-<slug>` branches | `implement-next`, `implement-alternatives` | `work-next`, `plan-next`, `implement-next`, `revise-story`, `review-feedback` |
| `fix/<name>` branches, kept apart because `feature/*` means a story | `fix-pipelines` | `fix-pipelines` |
| `**Refinement questions**` comment and its footer | `refine-story` | `refine-story` (ask only once), `read-story.md` |
| `**Deferred review finding**` comment, on another story | the implementing skills, as `build-change.md` says | `read-story.md` |
| `**Blocked**` comment | the implementing skills, as `build-change.md` says | `implement-next` (resume the branch), `review-feedback` (not a reply) |
| `Unblocks-PR` commit trailer | `revise-story` | `review-feedback` (not an answer to comments) |
| Reply left where the feedback is | `revise-plan`, `revise-story` | `review-feedback` |
| Review sections in the plan comment, PR or commit message | `review-plan`, `build-change.md` | the human reviewer |

Labels carry decisions about one story:

| Label | Set by | Read by |
|---|---|---|
| `needs-plan`, `skip-plan` | a person; `breakdown-feature` and `find-improvements` set `needs-plan` | `tasks` (eligibility) |
| `needs-human` | `build-change.md`, `fix-pipelines` | `tasks` (never eligible), `refine-story` |
| `needs-refinement` | `breakdown-feature`, a person; only a person removes it | `refine-story` |
| `needs-branch`, `skip-branch` | a person | `implement-next`, `work-next` |
| `needs-review`, `skip-review` | a person | `build-change.md`, `review-plan` |
| `make-alternatives` | a person | `implement-next`, `write-plan.md` |

Where a `needs-*` and a `skip-*` label conflict, `skip-*` wins.

## Configuration

`.microfactory/config.yaml` holds settings only, never secrets: credentials stay in the backend CLIs. `init-factory` writes it and its example is the reference for the keys; `customize` reads the keys from there. A new key also goes in the README's settings table. A missing key must keep existing projects working, so each reader states what it means.

| Keys | Acted on by |
|---|---|
| `backend`, `project`, the `jira_*`, `github_*` and `azure_devops_*` keys, `statuses`, `story_type`, `plan_by_default`, `order_by` | `tasks` |
| `current_sprint_only` | `tasks`; `start` mentions it |
| `max_planned_ahead`, `max_in_review`, `auto_revise_plan`, `auto_revise_implementation` | `work-next` |
| `review_quiet_period` | `review-feedback` |
| `plan_lookahead` | `plan-next` |
| `auto_plan` | `implement-next` |
| `feature_branches` | `implement-next`, `work-next` (dependencies), `fix-pipelines` |
| `review_passes` (formerly `deep_review`) | `build-change.md`, `review-plan` |
| `loop_interval` | `start` |

## Overrides

A project adds its own instructions in `.microfactory/overrides/`: `general.md` for every skill and `<skill>.md` for one. The most specific wins: `<skill>.md`, then the skill's section in `general.md`, then its general text, then the skill's own steps.

- Each skill that reads overrides says so in its **Project overrides** paragraph, with what no override can change. `customize` relies on that paragraph. `tasks`, `start`, `init-factory`, `install-agentize`, `review-feedback` and `customize` itself read none.
- Overrides name steps by title, so **step titles are an interface**: renaming one breaks the overrides that name it.
- A skill that borrows steps, from a shared file or another skill, applies the overrides for both, and its own win.

## Rules that hold everywhere

- **The backend holds the state of work, git holds the knowledge.** Coordination goes through assignee, status, labels and comments, never local files. What an iteration learned goes into the project's own files, not onto the story.
- **Claims are optimistic locks**: assign, wait, re-read, and only then transition. That is what makes concurrent sessions safe. There are two exceptions: the `todo` backend is single-user, and `fix-pipelines` claims nothing, so run either from one session at a time.
- **The loop is stateless.** Work is found from external state, never from what an earlier iteration remembers.
- **Finish before you start, and keep the reviewer fed but not flooded.** This is the reason for the order of `work-next`'s table and for the WIP limits.
- **Unattended skills never prompt.** They ask in a comment and move on. Skills that create a batch of stories are run by a person and ask before creating.
- **Nothing is published unreviewed.** Settings choose who reviews and how often, never whether. The one exception is resolving a conflict with the default branch, which the tests check and the PR names.
- **People gate, or automation does.** With feature branches, what the factory cannot settle goes to a person in the PR or the backlog. In direct mode nobody would read it, so the factory decides and fixes.
