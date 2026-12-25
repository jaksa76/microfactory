<img src="assets/icon.svg" alt="" width="128" height="128">

# Microfactory

An AI coding factory that fits in a Claude Code session. A plugin that turns a task backlog into a continuous stream of planned and implemented changes: agents pull issues from a task manager, implement them, and push code — continuously. Inspired by [AI Coding Factories](https://jaksa.wordpress.com/2025/08/07/ai-coding-factories/).

## How it works

No scripts, no containers, no daemon — the factory is a handful of markdown **skills**. A Claude Code session in your project claims an issue from your task manager, implements it, and pushes. Claude Code's `/loop` makes it repeat on an interval; the claim protocol (assign, wait, verify) makes several sessions safe to run side by side, because the task manager is the single source of truth.

```mermaid
flowchart TD
  B["Backlog"]
  S["Microfactory"]
  G["Product"]
  B -->|claim tasks| S
  S -->|push code| G
```

## Installation

Install the plugin in Claude Code:

```
/plugin marketplace add https://github.com/jaksa76/microfactory
/plugin install microfactory
```

Backend prerequisites: `acli` for Jira, `gh` for GitHub Issues, `az` with its `azure-devops` extension for Azure DevOps Boards, nothing for the TODO.md backend. `/microfactory:init-factory` checks for them and offers to install any that are missing — each install only after you approve it.

## Setup

Open Claude Code in the project you want the factory to work on and run:

```
/microfactory:init-factory
```

It interviews you (backend, project, planning, branching and review policy, loop interval), sets up the backend CLI (offering to install it if missing, with your approval), writes `.microfactory/config.yaml` (no secrets — safe to commit), and starts the work loop in the current session.

## Running

In an already-initialized project, `/microfactory:start` starts the loop at the interval from your config — no interview. Each iteration picks the most valuable next piece of work: it answers review feedback and fixes stuck PRs first, keeps one plan waiting for your review, then implements the next story, or plans ahead when there is nothing to implement.

`/microfactory:install-agentize` installs the companion [agentize](https://github.com/jaksa76/agentize) plugin, whose skills assess how ready a project is for agentic coding.

The finder skills look over the project and report ranked improvement candidates — `/microfactory:find-design-improvements` for refactorings and architecture, `/microfactory:find-testing-improvements` for the test suite, `/microfactory:find-library-improvements` for dependencies, and `/microfactory:find-ui-improvements` for the interface (it runs the app and looks at it).

`/microfactory:find-improvements` runs all four, merges and ranks what they found, shows you the list, and creates the ones you pick as tasks in your backend — so the factory has work to do. Nothing is created until you choose. They are read-only, so you decide which findings become backlog items.

`/microfactory:fix-pipelines` checks your overnight pipelines (e2e tests, Sonar, performance tests) and fixes the ones that failed, pushing to the default branch or opening a PR as `feature_branches` says. It finds the pipelines from your repo and its documentation, and does nothing if there are none or it cannot read their results. `/microfactory:fix-pipelines --tasks` raises a task per failed pipeline instead of fixing it. It is not part of the loop yet: run it yourself, from one session at a time.

One session does everything — planning, implementing and revising. Start more sessions the same way to scale out; the claim protocol keeps them from taking the same work (except on the TODO.md backend, which is single-user). When the loop has nothing to do, its report says what it is waiting for: plans to approve, PRs to review, a WIP limit.

You can also run a single iteration by invoking a skill directly, optionally for a specific issue:

```
/microfactory:implement-next MYPROJ-42
```

## Workflow

Issue state drives everything; the board is your monitor.

1. An issue starts in **To Do** (or as an open unassigned GitHub issue / `[ ]` TODO item).
2. If it needs planning (`needs-plan` label, or `plan_by_default: true` in config), the factory claims it, reads the plans already in flight and the next few stories so its design fits them, writes `plans/<KEY>.md`, pushes it, and transitions the issue to **Awaiting Plan Review**.
3. A human reviews the plan and transitions the issue to **Plan Approved** (or the status `statuses.plan_approved` names). To have the plan changed, comment on it and move the issue back to its initial status; the factory revises the existing plan and puts it back up for review. With `auto_revise_plan: true` you don't need to move it: the comment is enough, whether on the issue, on the plan's commit or on a PR.
4. The factory claims it and implements it, following the approved plan — or, where `auto_plan` is on, writing its own plan first and treating it as approved when the issue never went through planning. It reviews the change, runs the full tests, pushes, and transitions the issue to **Done** — or opens a PR and transitions to **In Review** when feature branches are enabled.
5. To send an implementation back, move it to the status implementation starts from: **Plan Approved** with `plan_by_default: true`, its initial status (**To Do**, or `[ ]` in a TODO file) otherwise — with `plan_by_default` off, the factory never implements from Plan Approved. The factory fixes the existing branch, answers the review and returns the story to **In Review**. With `auto_revise_implementation: true` you don't need to move it: review comments are enough, whether on the PR, on a commit or on the issue. A PR in review that conflicts with the default branch or fails CI needs neither: the factory fixes it by itself, and leaves your comments open.

Every implemented diff is reviewed before it is committed (only the resolution of a conflict with the default branch is not: the tests check it, and the PR description names the files). By default the review goes to **fresh agents**, in up to two passes: each reviews the whole change, the implementer fixes what it found, and the next pass also checks those fixes. A pass that finds nothing ends the review. The reviewers see the issue, the plan, the diff and your project's conventions, but not the implementer's reasoning — an author reads its own diff as intended rather than as written. The review brief is fixed by the skill (or is your project's own code-review skill or checklists, when `CLAUDE.md` or an override names them), not written by the implementer. Findings the implementer does not fix — rejected, deferred or pre-existing — are listed in the PR description for you to rule on, and security findings, broken written rules and defects in the plan cannot be waived by the implementer alone. `review_passes` sets the most passes (default 2). Set it to `0` if you would rather not spend the extra agents; the implementer then reviews its own change once, with the same brief.

Every plan is reviewed the same way before it is put up for your review: fresh agents check it against the issue and its designs, check every claim it makes about the code and the frameworks it relies on, and look for what it breaks, the tests it drops and the project rules it misses. The planner corrects the plan from their findings, and the comment that asks for your review lists the findings it did not fix and why. `review_passes: 0` and the review labels choose who reviews plans too; a plan never gets more than one pass.

Two optional WIP limits keep work from piling up in front of people: `max_planned_ahead` stops the factory planning new stories while that many plans wait for review or implementation, and `max_in_review` stops it starting new stories while that many wait for review (it still reworks stories sent back and PRs that conflict or fail CI). Without them, nothing stops planning from running ahead of review, or PRs from piling up.

Planned stories that build on each other are implemented in order: a story waits until the stories it depends on are implemented, not merged, and is built on their branch while they are in review.

Labels tune behavior per issue: `needs-plan` / `skip-plan` for planning, `needs-branch` / `skip-branch` for feature branches, `needs-review` / `skip-review` for the cold review (`skip-*` wins). `make-alternatives` has the implementer build two or three alternative implementations, each on its own branch and PR, for a reviewer to pick from. `needs-human` marks work an agent cannot do — a credential to provide, infrastructure to build: the implementer files such tasks itself when it meets one, no session ever claims them, and a story that cannot finish without one stays In Progress on its pushed `feature/<KEY>` branch until you have done the task and moved the story back.

On Jira and Azure DevOps the factory works on stories only — `Story` on Jira, the process's story type on Azure DevOps — and `story_type` names another type, or several. On Azure DevOps, `azure_devops_team` limits it to that team's area paths: give the factory a team of its own, and handing it a story is moving the story into that team's area. `current_sprint_only: true` limits planning and implementation to the current sprint, so the rest of the backlog waits until it is pulled into one. `order_by` picks the next issue by backlog rank (the default) or by priority, with rank breaking ties.

When a session picks an issue up it reads all of it: acceptance criteria and other fields, the parent and linked items, and the attachments that bear on the work, not just the title and description.

If a story is too vague to hand to the factory, `/microfactory:refine-story` sharpens it first. It works out whatever the codebase already answers, then **comments the few real product choices on the issue** and stops — a yes/no confirmation where one option obviously wins, a short menu where the choice is genuinely open, each with a default so ignoring it is safe. Answer in a reply whenever you get to it. It never edits your story — the answers stay in the thread, and `plan-next` and `implement-next` read the thread when they pick the issue up. Drop the `needs-refinement` tag yourself once the answers satisfy you. Nothing waits on you, so it runs as a loop of its own:

```
/loop 30m /microfactory:refine-story
```

Questions with obvious answers are dropped rather than asked, and asking nothing at all is a fine outcome — the point is to spend as little of your attention as possible. Each issue gets one round of questions and no more. Pass a key (`/microfactory:refine-story MYPROJ-42`) to refine one specific item.

And if you are starting from a spec rather than a backlog, `/microfactory:breakdown-feature <path-to-doc>` slices it into stories — vertical slices, walking skeleton first, each sized to a single implementation iteration, sequenced by dependency — and creates the ones you approve. The whole intake path is:

```
spec ──breakdown-feature──> stories ──refine-story──> specified stories ──plan-next──> plans ──implement-next──> code
```

On Jira and Azure DevOps, statuses are workflow statuses / work item states, and the names above are defaults: an optional `statuses:` map in `.microfactory/config.yaml` renames them (`init-factory` proposes the mapping), so a project with its own `Ready` or `Active` need not add duplicates. On Azure DevOps the process needs a state for each mapped status — by default `Planning`, `Awaiting Plan Review`, `Plan Approved` and `In Review` have to be added. On GitHub they map to labels (`in-progress`, `in-planning`, `awaiting-plan-review`, `plan-approved`, `in-review`); on the TODO.md backend they map to checkbox characters. See the skill files under `skills/` for the exact conventions.

## Customizing

To change how the factory behaves in your project without forking the plugin, write additional instructions in plain markdown under `.microfactory/overrides/`. Start with one file, `general.md`:

```markdown
Never touch anything under `vendor/`.

## implement-next
After the Implement step, run `make e2e-smoke`; it must pass before the review.

## plan-next
Every plan needs a Rollout section.
```

Text before the first `##` heading (or under `## all`) applies to every skill; a `## <skill>` section applies to that skill only. When a section grows, move it into `.microfactory/overrides/<skill>.md`; the skill-specific file wins over `general.md`, and both win over the skill's own steps. Refer to steps by their title, not their number. Overrides cannot weaken the factory's safeguards — the claim protocol, review before commit, approval gates, no secrets — and ones that try, name a step that does not exist, or need a human in an unattended loop are ignored and reported. Overrides change how the factory behaves; how your project builds and is laid out belongs in `CLAUDE.md`, and an on/off switch belongs in `.microfactory/config.yaml`. They are project policy for unattended loops, so review changes to them like code.

You do not have to write these files by hand: `/microfactory:customize always run make e2e-smoke after implementing` works out where the rule belongs, checks it against the safeguards and the real step names, shows the change and writes it once you approve (it does not commit). `/microfactory:customize list` shows what is overridden, `explain` says what each override does and whether it is being ignored, and `remove` and `extract` tidy up as the file grows.

## Legacy

The previous implementations live on the `legacy` branch, under `legacy/`: `legacy/bash-factory/` (bash scripts + Docker worker containers, with its full test suite) and `legacy/hub/` (the original hub-based design).

## License

Copyright 2025-2026 [Codomain d.o.o.](https://codomain.io)

Licensed under the [Apache License 2.0](LICENSE). Unless you state otherwise, contributions you submit are under the same license.
