<img src="assets/icon.svg" alt="" width="128" height="128">

# Microfactory

A software factory that fits in a Claude Code session. You keep a list of what you want built; Microfactory takes the items one by one, implements them, tests them and pushes the code.

## What is a software factory?

When you code with an AI assistant, you usually work on one thing at a time: you describe a change, wait, look at the result, and describe the next one. The assistant only works while you are prompting it.

A software factory turns this around. You write the work down as **stories** in a backlog: short descriptions of something the product should do. AI agents take stories from the backlog and turn them into tested code, one after another, without waiting for a prompt. Your job moves to the two ends: deciding what to build, and judging what was built.

```mermaid
flowchart LR
  Y["You"] -->|write stories| B["Backlog"]
  B -->|next story| M["Microfactory"]
  M -->|tested code| P["Product"]
  P -->|try it, review it| Y
```

You choose how closely to supervise. The factory can push straight to your default branch, open a pull request for every story, or show you a plan before it writes any code.

Microfactory is a small version of this idea: a Claude Code plugin made of markdown instructions (**skills**), with no server or containers to run. It works from the task tracker you already use: Jira, GitHub Issues, Azure DevOps Boards, or a plain `TODO.md` file. For the background, read [AI Coding Factories](https://jaksa.wordpress.com/2025/08/07/ai-coding-factories/).

## Quickstart

This builds your first story using a `TODO.md` file as the backlog, so you need no task tracker. You need [Claude Code](https://code.claude.com/docs) and a git repository that you can push to. The factory pushes to the default branch in this setup, so use a project where that is fine.

**1. Install the plugin.** In Claude Code:

```
/plugin marketplace add https://github.com/jaksa76/microfactory
/plugin install microfactory
```

**2. Write a story.** Create `TODO.md` in the root of your project, with something small that your project needs. Then commit and push it:

```markdown
- [ ] TODO-1 - Add a health check endpoint at /health that returns the app version
```

**3. Set up the factory.** Open Claude Code in the project and run:

```
/microfactory:init-factory
```

It asks how you want to work. Choose the `todo` backend and `TODO.md` as the project, say no to planning and feature branches, and keep the defaults for the rest. It saves your answers in `.microfactory/config.yaml`, which holds no secrets and is safe to commit.

**4. Watch it work.** Setup ends by starting the loop. The factory claims your story (`[ ]` becomes `[>]`), implements it, reviews and tests the change, pushes it, and marks the story done (`[x]`). Claude Code asks before running commands you have not allowed, so stay nearby for the first story.

**5. Keep going.** Add more stories to `TODO.md`. The loop looks for work every 10 minutes for as long as the session is open. To stop it, ask Claude to stop the loop or close the session. To start it again later, run:

```
/microfactory:start
```

From here, connect your real [task backend](#task-backends), then turn on [planning](#planning) or [feature branches](#feature-branches) if you want to review the work before it lands.

## How it works

Every story moves through statuses in your backlog, so your board shows what the factory is doing. The basic path is:

**To Do → In Progress → Done**

Features such as planning and feature branches add steps where the story waits for you.

On each round of the loop, the factory picks one piece of work and finishes it:

1. **Choose.** Work already under way comes first, such as a story you sent back. Then come new stories, from the top of the backlog.
2. **Claim.** It assigns the story to itself, so nobody else takes it.
3. **Read.** It reads the whole story: description, acceptance criteria, comments, linked items and relevant attachments.
4. **Build.** It implements the change with its tests, has it reviewed, and runs the full test suite.
5. **Deliver.** It pushes the code and updates the story.

When there is nothing to do, it says what it is waiting for, such as a plan you need to approve, and looks again at the next interval.

The factory follows your project's `CLAUDE.md`. The better that file explains how to build, test and structure the code, the better the results.

To build one particular story without the loop, name it:

```
/microfactory:implement-next MYPROJ-42
```

## Features

Each feature is controlled by settings in `.microfactory/config.yaml`, by labels on individual stories, or both. Edit the file directly, or run `/microfactory:init-factory` again. [Reference](#reference) lists every setting and label.

### Task backends

The backend is where your stories live. `/microfactory:init-factory` checks for the tool it needs, offers to install it if it is missing, and helps you log in. Credentials stay in that tool, never in the factory's files.

| Backend | `backend` | Tool | How statuses are shown |
|---|---|---|---|
| Jira | `jira` | `acli` | workflow statuses |
| GitHub Issues | `github` | `gh` | labels such as `in-progress` and `in-review` |
| Azure DevOps Boards | `azure-devops` | `az` with the `azure-devops` extension | work item states |
| Markdown file | `todo` | none | the character in the checkbox |

**Jira and Azure DevOps** need a status for each step you use: `Planning`, `Awaiting Plan Review` and `Plan Approved` for planning, `In Review` for feature branches. If your board has its own names for these, [map them](#using-your-own-status-names) instead of adding new ones.

**GitHub Issues** have no statuses, so you move a story by changing its labels. To approve a plan, replace `awaiting-plan-review` with `plan-approved`. To move a story back to To Do, remove its status label.

**`TODO.md`** uses `[ ]` for To Do, `[~]` Planning, `[?]` Awaiting Plan Review, `[p]` Plan Approved, `[>]` In Progress or In Review, and `[x]` Done. It is for a single session. The other backends can be shared by several.

Labels on a story in `TODO.md` go in brackets after its key: `- [ ] TODO-2 [needs-plan] - Rework the login flow`.

#### Using your own status names

On Jira and Azure DevOps, `/microfactory:init-factory` asks which of your statuses plays each role. To change the mapping later, run it again or edit `statuses` in `.microfactory/config.yaml`. List only the names that differ from the defaults:

```yaml
statuses:
  initial: Ready for Dev
  plan_approved: Ready to Build
  in_progress: [Active, Doing]
  in_review: ~
```

| Key | Default on Jira | Default on Azure DevOps |
|---|---|---|
| `initial` | `To Do` | `New`, `To Do` or `Proposed` |
| `planning` | `Planning` | `Planning` |
| `awaiting_plan_review` | `Awaiting Plan Review` | `Awaiting Plan Review` |
| `plan_approved` | `Plan Approved` | `Plan Approved` |
| `in_progress` | `In Progress` | `In Progress`, `Active`, `Doing` or `Committed` |
| `in_review` | `In Review` | `In Review` |
| `done` | `Done` | `Done` or `Closed` |

- **Several names:** give a list if more than one of your statuses fits. The factory recognises all of them, and moves stories to the first one the board accepts.
- **No such status:** use `~` to skip the step. Only `planning`, `in_progress` and `in_review` can be skipped.
- **Keep the names distinct:** no status may play two roles, defaults included. For example, on Azure DevOps you cannot use `Active` for `plan_approved` unless you also change `in_progress`.
- **Check `plan_approved` first:** with `plan_by_default: true`, the factory starts implementing every unassigned story already in that status.

The rest of this README uses the default Jira names. The names on GitHub and in `TODO.md` are fixed.

### Planning

With planning, the factory writes down how it intends to build a story, and waits for your approval before writing code. It is much cheaper to correct a plan than an implementation, so this pays off for large or risky stories.

**To Do → Planning → Awaiting Plan Review → Plan Approved → In Progress → …**

- **Plan every story:** set `plan_by_default: true`. Label a story `skip-plan` to exempt it.
- **Plan only some stories:** leave the setting off and label those stories `needs-plan`.

The factory writes the plan to `plans/<KEY>.md`, pushes it, and links it from the story. Then it is your turn:

- **To approve it** with `plan_by_default: true`, move the story to **Plan Approved**. With the setting off, remove the `needs-plan` label and move the story back to **To Do** instead. The factory then implements it, following the plan.
- **To change it**, comment on the story and move it back to **To Do**, keeping `needs-plan` if it has it. The factory revises the plan and asks for your review again. You can also edit the plan file yourself.

If you want a written plan without the approval step, set `auto_plan: true`: the factory writes a plan for any story without one and carries straight on.

### Feature branches

By default the factory pushes to the default branch. With feature branches, each story gets its own `feature/<KEY>` branch and a pull request, and nothing lands until you merge it.

**To Do → In Progress → In Review → you merge**

- **For every story:** set `feature_branches: true`. Label a story `skip-branch` to exempt it.
- **For some stories:** leave the setting off and label those stories `needs-branch`.

**To get something changed**, the quickest way is usually to check out the branch, fix it with an agent on your own machine, push, and approve the pull request.

**To send the story back to the factory instead**, comment on the pull request and move the story back to **Plan Approved** if you use `plan_by_default: true`, or to **To Do** if you don't. The factory updates the same branch, answers your comments and returns the story to **In Review**.

If a pull request conflicts with the default branch or fails CI, the factory fixes it without being asked.

### Code and plan review

Authors tend to see what they meant to write, not what they wrote, and AI agents are no different. So every change is reviewed by a **fresh agent** before it is committed. It sees the story, the plan, the code and your project's conventions, but not the reasoning of the agent that wrote the change. The author fixes the findings, and a second fresh agent checks the result unless the first found nothing. Plans get one such review before they reach you.

Anything found but not fixed is listed with the reason, in the pull request or, without one, the commit message. In a pull request, unresolved security problems and broken project rules are listed at the top for you to decide.

This is on by default, and costs extra tokens. `review_passes` sets the maximum number of reviews per change (default 2). With `0`, the author checks its own work once instead. Label a story `needs-review` or `skip-review` to decide for that story alone.

**Don't add another AI reviewer to your pull requests.** By the time you see one, fresh agents have already been over the code. If you want more automated review, raise `review_passes`: the findings are then fixed before the pull request opens, instead of becoming comments that somebody has to handle. Spend your own review on what people catch and agents don't: whether this is what you wanted, whether it feels right to use, and whether it fits where the product is going.

### WIP limits

The factory can produce plans and pull requests faster than you can review them. Plans that wait go stale, and pull requests that wait start to conflict. Work-in-progress limits make it pause instead:

- `max_planned_ahead: 5` stops planning new stories while five plans are waiting for review or implementation.
- `max_in_review: 3` stops starting new stories while three are waiting for your review.

Revisions continue either way, because they help the queue shrink. There are no limits unless you set them.

### Human tasks

Some work needs a person: creating an account, providing a credential, setting up infrastructure. When the factory runs into something like this, it adds a story labelled `needs-human` that says what is needed. The factory never picks those up. You can use the label yourself to keep it away from a story.

If the original story cannot be finished without your help, it stays **In Progress**, with its work so far on a pushed branch and a comment explaining what is missing. Once you have done the task, unassign the story and move it back to **Plan Approved** if you use `plan_by_default: true`, or to **To Do** if you don't. The factory continues from the branch.

## Advanced

### Preparing stories

The factory builds what the story says, so vague stories give disappointing results. Two skills help you write better ones.

**Starting from a spec**, `breakdown-feature` splits a document into small stories in a sensible order, and adds the ones you approve to the backlog:

```
/microfactory:breakdown-feature docs/my-feature.md
```

**Starting from a vague story**, `refine-story` works out what it can from the code and posts the remaining product questions as a comment, each with a default answer. Reply when you like; the factory reads the thread when it picks up the story. It takes stories labelled `needs-refinement` and stories with nothing but a title, asks once per story, and never edits them. Run it for one story, or in a session of its own as a loop:

```
/microfactory:refine-story MYPROJ-42
/loop 30m /microfactory:refine-story
```

Refinement does not hold a story back: the factory may start on it before you have answered.

### Finding improvements

A codebase that grows quickly also needs looking after. `/microfactory:find-improvements` examines the project, shows you a ranked list of suggestions, and turns the ones you pick into stories. It combines four skills that you can also run separately. These only report and change nothing:

| Skill | Looks at |
|---|---|
| `/microfactory:find-design-improvements` | code structure and architecture |
| `/microfactory:find-testing-improvements` | missing, slow and flaky tests |
| `/microfactory:find-library-improvements` | vulnerable, outdated and redundant dependencies |
| `/microfactory:find-ui-improvements` | usability and accessibility, by running the app |

To see how well prepared your project is for AI agents, `/microfactory:install-agentize` installs the companion [agentize](https://github.com/jaksa76/agentize) plugin.

### Fixing pipelines

`/microfactory:fix-pipelines` checks the latest results of your overnight pipelines, such as end-to-end tests, Sonar and performance tests, and fixes the ones that failed. It finds them from your repository and its documentation. Add `--tasks` to create stories for the failures instead of fixing them.

It is not part of the loop. Run it yourself, from one session at a time.

### Choosing the work

The factory takes stories in backlog order: your drag-and-drop order on Jira and Azure DevOps, oldest first on GitHub, top to bottom in `TODO.md`. If a story's plan says it depends on another, it waits until that one is implemented.

On Jira and Azure DevOps you can narrow this down:

- `order_by: priority` uses the priority field first, then backlog order.
- `current_sprint_only: true` ignores everything outside the current sprint.
- `story_type` names the item types to work on, if yours are not the standard story type. Epics, tasks and bugs are ignored by default.
- `azure_devops_team` limits the factory to one team's area. You can give the factory a team of its own, and hand it a story by moving the story there.

### Automatic revision

Normally you send work back by moving the story. The factory can also react to comments alone, but **we don't recommend it**. It adds another queue: after you comment, the story waits for the factory to pick it up, and then waits for you to review it again. It is faster to fix the problem with an agent on your own machine while you have it in mind, and approve the pull request. For a plan, edit the plan file and approve it.

If you still want it, these settings turn it on:

- `auto_revise_plan: true` for plans
- `auto_revise_implementation: true` for implementations

Comments count wherever you leave them: on the story, the commit or the pull request. The factory waits until you have been quiet for 15 minutes, so that it answers all your comments together. `review_quiet_period` changes the wait.

### Alternatives

Sometimes you can only choose between designs once you see them working. Label a story `make-alternatives`, and the factory builds two or three different implementations, each with its own branch and pull request. Merge the one you prefer and close the others.

### Running several sessions

One session does everything: planning, implementing and revising. To go faster, run `/microfactory:start` in more sessions, each in its own clone of the project. They coordinate through the backlog: a session assigns itself a story, waits, and checks that it still holds it before starting, so two sessions do not build the same thing.

This does not work with the `TODO.md` backend, which is for a single session.

### Customizing

When no setting does what you need, write your own instructions in `.microfactory/overrides/general.md`:

```markdown
Never touch anything under `vendor/`.

## implement-next
After the Implement step, run `make e2e-smoke`; it must pass before the review.

## plan-next
Every plan needs a Rollout section.
```

Text at the top applies to every skill, and text under a skill's name applies to that skill. If a section grows long, move it to its own file, `.microfactory/overrides/<skill>.md`, which wins over `general.md`.

You can also describe what you want, and approve the change before it is written:

```
/microfactory:customize always run make e2e-smoke after implementing
```

`/microfactory:customize list` shows your overrides, and `explain` tells you what each one does.

Overrides cannot switch off the safeguards, such as claiming, review before commit and keeping secrets out of files. Ones that try are ignored and reported. Review changes to these files as you would code, because they steer agents that run unattended. Facts about your project, such as how to build it, belong in `CLAUDE.md` instead.

## Reference

### Settings

These go in `.microfactory/config.yaml`. Only `backend` and `project` are needed on every backend.

| Setting | Default | What it does |
|---|---|---|
| `backend` | | `jira`, `github`, `azure-devops` or `todo` |
| `project` | | Jira key, GitHub `owner/repo`, Azure DevOps project, or path to the TODO file |
| `loop_interval` | `10m` | how often an idle loop looks for work |
| `plan_by_default` | `false` | require an approved plan for every story |
| `auto_plan` | `false` | write a plan for stories without one, with no approval |
| `plan_lookahead` | `5` | how many upcoming stories to consider when planning; `0` for none |
| `feature_branches` | `false` | use a branch and pull request for every story |
| `review_passes` | `2` | most fresh-agent reviews per change; `0` for self-review |
| `max_planned_ahead` | no limit | pause planning at this many waiting plans |
| `max_in_review` | no limit | pause new stories at this many in review |
| `auto_revise_plan` | `false` | revise plans when you comment |
| `auto_revise_implementation` | `false` | revise implementations when you comment |
| `review_quiet_period` | `15m` | how long to wait after your last comment; `0` for no wait |

Jira and Azure DevOps only:

| Setting | Default | What it does |
|---|---|---|
| `order_by` | `rank` | `rank` (backlog order) or `priority` |
| `current_sprint_only` | `false` | work only on the current sprint |
| `story_type` | the standard story type | item type to work on, or a list of them |
| `statuses` | see [the defaults](#using-your-own-status-names) | your board's status names |
| `azure_devops_team` | none | the Azure DevOps team whose area to work in |

Setup also fills in the account settings your backend needs: `jira_site` and `jira_account_id`, `github_username`, or `azure_devops_org` and `azure_devops_user`.

### Labels

A `skip-` label wins over its `needs-` counterpart and over the setting.

| Label | Effect on the story |
|---|---|
| `needs-plan` / `skip-plan` | plan it first, or don't |
| `needs-branch` / `skip-branch` | use a branch and pull request, or don't |
| `needs-review` / `skip-review` | have fresh agents review it, or don't |
| `needs-refinement` | `refine-story` asks its open questions |
| `make-alternatives` | build two or three versions to choose from |
| `needs-human` | left for a person |

## Legacy

The previous implementations live on the `legacy` branch, under `legacy/`: `legacy/bash-factory/` (bash scripts and Docker containers) and `legacy/hub/` (the original hub-based design).

## License

Copyright 2025-2026 [Codomain d.o.o.](https://codomain.io)

Licensed under the [Apache License 2.0](LICENSE). Unless you state otherwise, contributions you submit are under the same license.
