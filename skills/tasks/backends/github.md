# GitHub Issues backend (via gh)

All operations use the `gh` CLI against the repo from `.microfactory/config.yaml` (`project` = `owner/repo`, `github_username` = your assignee login). Issue numbers are the issue keys.

## Setup

Prerequisites: the `gh` CLI installed and logged in.

- **Detect** (also the check run before every other subcommand): `gh --version`, then `gh auth status`.
- **Install `gh`** if missing, after the user approves: `winget install --exact --id GitHub.cli` on Windows, `brew install gh` on macOS, the distribution package or GitHub's apt/dnf repository on Linux (https://github.com/cli/cli#installation). Open a new shell if the binary is not on `PATH` afterwards.
- **Log in** if `auth status` fails: suggest `! gh auth login`.
- **Config values**: `gh api user --jq .login` → `github_username`.

## Finding eligible issues

List **open, unassigned** issues, oldest first (sort by issue number ascending). Eligibility by mode and the `plan_by_default` setting:

| Mode | plan_by_default | Eligible when |
|---|---|---|
| planning | true | not labeled `skip-plan` |
| planning | false | labeled `needs-plan` |
| implementation | true | labeled `plan-approved` or `skip-plan` |
| implementation | false | not labeled `needs-plan` |
| plan-review | either | labeled `awaiting-plan-review` |
| implementation-review | either | labeled `in-review` |

Unassigned issues can still be mid-workflow, so planning and implementation also exclude issues with a status label (`in-progress`, `in-planning`, `awaiting-plan-review`, `in-review`), and planning also excludes `plan-approved`. Both also exclude issues labeled `needs-human`.

Example (implementation, plan_by_default true):

```
gh issue list --repo owner/repo --state open --json number,title,labels,assignees \
  --jq '[.[] | select((.assignees | length) == 0)
             | select([.labels[].name] | (index("plan-approved") != null or index("skip-plan") != null))
             | select([.labels[].name] | any(. == "in-progress" or . == "in-planning" or . == "awaiting-plan-review" or . == "in-review" or . == "needs-human") | not)]
       | sort_by(.number)'
```

Adapt quoting to the user's shell (jq filters need different escaping on Windows).

## Claiming an issue

Other factory sessions may be claiming concurrently, so follow this optimistic-locking protocol exactly:

1. List eligible issues as above. If none, there is no work — stop.
2. Take the **first** (lowest number).
3. Assign yourself and mark in progress: `gh issue edit <N> --repo owner/repo --add-assignee <github_username> --add-label "in-progress"` (and `--remove-label` for `awaiting-plan-review` or `in-review` when the issue has it)
4. **Wait about 5 seconds**, then re-fetch the issue's assignees.
5. If you are not among the assignees, another worker won the race — go back to step 1.
6. Planning mode only: swap labels — `gh issue edit <N> --add-label "in-planning" --remove-label "in-progress"`.
7. Read the complete issue (*Viewing an issue*).

With a key, skip steps 1–2 and take that issue; at step 5 the claim fails instead of going back to step 1.

## Viewing an issue

`gh issue view <N> --repo owner/repo --json number,title,body,labels,assignees,state,milestone` gives the content; GitHub issues have no other content fields. Build the complete item (the `tasks` skill, *The complete item*) from it plus:

- **Links**: the parent issue and sub-issues, from `gh api graphql -f query='query { repository(owner:"<owner>", name:"<repo>") { issue(number: <N>) { parent { number title } subIssues(first: 50) { nodes { number title } } } } }'`, and the issues the body references as `#<n>`, with their titles.
- **Attachments**: files and images dragged into an issue are links in the body (`https://github.com/user-attachments/…`). Those of a private repository need the user's browser session; when one cannot be downloaded, name it in the plan rather than guessing what it shows.

GitHub has no issue types the factory reads, so every issue is in scope.

## Creating an issue

```
gh issue create --repo owner/repo --title "<title>" --body "<body>" --label "<label>"
```

If a label does not exist the command fails — create it (`gh label create <name> --repo owner/repo`) and retry, as with transitions. Leave the new issue **unassigned and open**: creation is not part of the claim protocol, and an assigned issue is not claimable by any session.

## Updating an issue

```
gh issue edit <N> --repo owner/repo --title "<title>" --body "<body>"
```

Pass only the parts you are changing. Updating an issue's content never changes its assignee or status labels — editing is not claiming.

## Other operations

- **List**: `gh issue list --repo owner/repo --state open --json number,title,labels,assignees --limit 100` (`--state all` for closed ones too); newest first by default. `scoped` changes nothing.
- **List by status** (`list in`, and `count`, which is the number of results): open issues by status label (*Transition* below), any assignee: `gh issue list --repo owner/repo --state open --json number,title,labels --limit 1000`, keeping the issues carrying the label of any status asked for. Labels accumulate — an implemented issue keeps `plan-approved` beside `in-progress` or `in-review` — so an issue is `plan-approved` only when it carries none of `in-progress`, `in-planning`, `awaiting-plan-review` or `in-review`.
- **View**: as *Viewing an issue*.
- **Comment**: `gh issue comment <N> --repo owner/repo --body "<text>"`
- **List comments**: `gh issue view <N> --repo owner/repo --json comments` — oldest first, each with `author.login`, `body`, `createdAt`, `url`, and `viewerDidAuthor` (true for comments this account wrote). `comments` is also a valid `gh issue list --json` field, so a scan that needs comments for several issues can fetch them in the same call as eligibility.
- **Transition**: GitHub has no issue statuses; the factory maps them to labels:

| Status | Label changes |
|---|---|
| In Progress | add `in-progress` |
| Planning | add `in-planning`, remove `in-progress` |
| Awaiting Plan Review | add `awaiting-plan-review`, remove `in-planning`, **remove yourself as assignee** |
| Plan Approved | done by a human reviewer: they add `plan-approved`, remove `awaiting-plan-review` (or `in-review`, to send an implementation back). To send a plan back, they remove `awaiting-plan-review` alone. |
| In Review | add `in-review`, remove `in-progress`, **remove yourself as assignee** |
| Done | remove `in-progress`/`in-review`, then `gh issue close <N>` |

Missing labels on the repo make `--add-label` fail — create the label (`gh label create <name> --repo owner/repo`) and retry. Treat failed label changes after work is done as warnings, not errors.
