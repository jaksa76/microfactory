---
name: init-factory
description: Set up the microfactory for the current project. Interviews the user, writes .microfactory/config.yaml, sets up the task backend (Jira via acli, GitHub via gh, Azure DevOps via az, or a local TODO.md), installing missing CLIs with approval, and starts the work loop. Use when the user wants to initialize, configure, or reconfigure the factory.
---

# Initialize the Microfactory

Set up the current project so the factory's loop (`work-next`, which hands each piece of work to `plan-next` or `implement-next`) can run continuously. All commands below are examples — adapt them to the user's OS and shell (Windows/macOS/Linux).

## 1. Interview the user

Ask (with AskUserQuestion where options fit, free text otherwise):

1. **Task backend**: `jira`, `github`, `azure-devops`, or `todo` (a local TODO.md file).
2. **Project identifier**: Jira project key (e.g. `MYPROJ`), GitHub `owner/repo`, Azure DevOps project name, or the path to the TODO file.
3. **Plan by default?** If yes, every issue needs an approved plan before implementation (issues labeled `skip-plan` are exempt). If no, only issues labeled `needs-plan` go through planning.
4. **Auto-plan?** When an implementation-eligible issue has no plan, should the implementer write one for itself and treat it as approved? Default no — the implementer then works from the issue and its refinement thread, and only issues that went through planning have a plan. Independent of question 3: `needs-plan` issues still wait for an approved plan either way.
5. **Feature branches?** If yes, implementation happens on `feature/<KEY>` branches with a pull request (issues labeled `skip-branch` are exempt). If no, work lands on the default branch (issues labeled `needs-branch` still get a branch).
6. **Review passes**: how many cold reviews — by fresh agents, because an author reads its own diff as intended rather than as written — each implementation gets at most before it is committed. Each pass reviews the whole change and its findings are fixed before the next; the review stops early when a pass finds nothing. Default 2. With 0, the implementer reviews its own diff once instead, and the planner its own plan; with 1 or more, each plan gets one cold review. Issues labeled `needs-review` get the cold review even at 0, and `skip-review` exempts an issue either way.
7. **Auto-revise plans?** Only when planning is used (plan by default, or `needs-plan` issues expected). If yes, the factory picks up a plan awaiting review as soon as it has feedback it has not answered — a comment on the issue, on the plan's commit, or on a PR that changes it — revises the plan and puts it back up for review. If no (the default), a plan is revised only after a human moves the issue back to its initial status.
8. **Auto-revise implementations?** If yes, the factory picks up a story in In Review as soon as it has review feedback it has not answered — on its PR, on a commit, or on the issue — fixes the branch and hands the story back to review. If no (the default), review comments are addressed only after a human moves the story back to Plan Approved. Either way, the factory fixes a PR in review that conflicts with the default branch or fails CI. This only matters for work that goes through PRs: with feature branches off, ask it only if the user expects `needs-branch` issues.
9. **Current sprint only?** Only for `jira` and `azure-devops`; `github` and `todo` have no sprints, so skip it for them. If yes, planning and implementation take only items in the current sprint, and the rest of the backlog waits until someone adds it to a sprint. Refinement still covers the whole backlog. Default no. Which team's sprint, and on Azure DevOps which team's area paths the factory works in, is asked by `setup` in step 2.
10. **Order by**: only for `jira` and `azure-devops`. `rank` (the default) is the backlog's drag-and-drop order. `priority` uses the priority field, highest first, with rank breaking ties.
11. **WIP limits**: how much work may wait on people before the factory stops taking more. Both default to no limit (leave the key out).
   - `max_planned_ahead` — only when planning is used (question 3, or `needs-plan` issues expected): the factory plans no new story while this many plans await review or implementation. Waiting plans go stale as the default branch moves.
   - `max_in_review` — only with feature branches (question 5): the factory starts implementing no new story while this many await review, and still reworks stories sent back and PRs that conflict or fail CI (question 8 lets it also revise stories with review feedback). PRs that wait conflict with each other and re-run CI each time one merges.
12. **Loop interval**: how often the loop looks for work when it is idle. Default 10 minutes. An iteration still running when the next tick comes is not interrupted, so the interval does not limit how long a story takes.

## 2. Set up the backend

Run the `tasks` skill's `setup` subcommand for the chosen backend. Its backend doc says what the tool needs: it detects the CLI, extension and login, **offers to install whatever is missing and waits for the user's approval before each install**, helps with the login (suggesting `! <login command>` where the user must do it interactively), and gives you the values the config file needs (`jira_site` and `jira_account_id`, `github_username`, `azure_devops_org`, `azure_devops_user` and `azure_devops_team` — which `setup` requires when the user wants the current sprint only, so tell it that — plus `story_type` on Jira and Azure DevOps when the project's stories are not the default type). For the todo backend it verifies the TODO file exists and offers to create it.

If the user declines an install, stop and tell them what to run themselves; do not continue to write a config for a backend that cannot work.

Never write tokens or secrets anywhere — the backend CLIs store their own credentials.

## 3. Map the statuses

Only for `jira` and `azure-devops` — `github` and `todo` do not rename statuses, so skip this step for them.

The factory uses seven statuses (`initial`, `planning`, `awaiting_plan_review`, `plan_approved`, `in_progress`, `in_review`, `done`); the `tasks` skill's *Status names* and the backend doc's table give their default names. A project whose workflow already has its own names can map them instead of adding duplicates.

1. **Get the project's real statuses.** Azure DevOps: the state lists `setup` produced for each type. Jira: `acli` cannot list a project's statuses, so ask the user for the names of the ones that match.
2. **Ask which status plays each role**, pre-filled with the existing config's `statuses:` when there is one and the defaults otherwise (AskUserQuestion where options fit). `planning`, `in_progress` and `in_review` may be skipped (`null`); the other four must be set.
3. **Validate the resolved values** — what each key ends up as, defaults included, not just the keys the user typed. Names must be distinct across all seven (compare case-insensitively, and lists must not overlap): if `plan_approved` shared a name with `initial`, approved items would look unplanned and the claim logic would break; if it is `Active` while `in_progress` still defaults to a list containing `Active`, an item the implementer just claimed would look plan-approved. Ask again on a clash.
4. **Warn before pointing `plan_approved` at a status that already holds items** — only when it is mapped to a name that is neither the default nor already in the existing config. Count the items in it (a JQL or WIQL count; a status that does not exist yet counts as zero, even where the query errors) and, when there are any, show the number and ask for confirmation: the implementer picks up everything in that status as soon as the loop starts.
5. **Azure DevOps only:** run the backend doc's *Checking the mapping* section; it stops with instructions when a mapped state does not exist yet.
6. **Keep only the differences.** The keys that differ from the defaults go under `statuses:` in the next step; when none differ, write no `statuses:` block.

## 4. Check the scope and the sprint filter

Only for `jira` and `azure-devops`. Count the open items in the factory's scope with the `tasks` skill's `list open scoped`: the story type, and on Azure DevOps the team's areas. If none, say which types and areas were used: the factory will sit idle until stories of that type are in that area — on a new team dedicated to the factory, that is expected until someone moves stories into its area.

When the user wants the current sprint only, also count the in-scope items in the current sprint, adding the backend doc's sprint condition: `sprint in openSprints()` on Jira, the `@CurrentIteration` condition with the chosen team on Azure DevOps. If the query fails, fix the cause before going on (on Azure DevOps that is usually the team name). If it returns nothing, tell the user the factory will sit idle until a sprint is open with items in it. A Kanban board never has one. Ask whether to keep the setting.

## 5. Write the configuration file

Create `.microfactory/config.yaml` in the project root (settings only, no secrets — safe to commit):

```yaml
backend: jira              # jira | github | azure-devops | todo
project: MYPROJ            # Jira key | owner/repo | Azure DevOps project | path to TODO.md
plan_by_default: false
auto_plan: false
feature_branches: false
review_passes: 2
auto_revise_plan: false
auto_revise_implementation: false
# review_quiet_period: 15m # optional: auto-revise waits until feedback has been quiet this long; absent = 15m, 0 = no wait
# plan_lookahead: 5        # optional: next stories plan-next reads as context; absent = 5, 0 = off
# max_planned_ahead: 5     # optional WIP limits; absent = no limit
# max_in_review: 3
loop_interval: 10m
# jira and azure-devops only:
current_sprint_only: false
order_by: rank             # rank | priority
# story_type: Task         # optional, only when the stories are not the default type
                           # (Story on Jira, the requirement category on Azure DevOps); a name or a list
# jira backend only:
jira_site: mycompany.atlassian.net
jira_account_id: "712020:abc..."
# github backend only:
github_username: octocat
# azure-devops backend only:
azure_devops_org: https://dev.azure.com/myorg
azure_devops_user: me@example.com
azure_devops_team: Microfactory     # optional: the team whose areas (and sprint) the factory works in
# jira and azure-devops only, optional — write it only for statuses that differ from the
# defaults (a name or a list; ~ skips planning, in_progress or in_review). Example:
# statuses:
#   plan_approved: Ready
#   in_progress: Active
```

Include only the keys relevant to the chosen backend. If a config file already exists, show it — its `statuses:` block included — and ask before overwriting. An older file's `deep_review` is replaced by `review_passes`: `false` becomes 0, `true` becomes 2.

## 6. Start the loop

Invoke `/microfactory:start`. One session plans, implements and revises, picking the most valuable piece of work each iteration, so there is no second session to set up. Tell the user that more sessions, started the same way in the same project or elsewhere, add capacity, and that the claim protocol keeps them from taking the same work — except on the `todo` backend, which is single-user: there, run one session.

Finally, mention that the project can add its own instructions for any skill under `.microfactory/overrides/` (`general.md` to start; see the README's *Customizing* section), and that `/microfactory:customize` adds, explains and removes them for the user. Do not create those files.
