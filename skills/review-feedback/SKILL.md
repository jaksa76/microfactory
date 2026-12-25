---
name: review-feedback
description: Gather the unaddressed review feedback on a story's implementation or plan from every place a reviewer can leave it — PR reviews and comments, comments on commits, and the issue's comments — and say whether there is any. Takes `implementation <KEY>` or `plan <KEY>`. Loaded by work-next to decide whether a story in review needs revising, and by revise-story and revise-plan to collect what to fix. Read-only.
---

# Review feedback

Arguments: what is under review (`implementation` or `plan`) and the story's key. Returns each piece of **unaddressed** feedback with its source, author, time, location (file and line when it has one), text and link — or that there is none — and whether the review round is over (below). Writes nothing.

## Sources

Read every source that applies; a reviewer uses whichever is at hand, and feedback in one place is as binding as in another.

| Source | For an implementation | For a plan |
|---|---|---|
| **Pull requests** | the story's PRs: those from its `feature/<KEY>` branches (`gh pr list --head feature/<KEY> --state all`, `az repos pr list --source-branch feature/<KEY> --status all`) — review threads, inline review comments, general comments, and reviews that request changes (on Azure Repos, *Waiting for author* and *Rejected* votes) | any PR that changes `plans/<KEY>.md`, where a project sends plans through one |
| **Commits** | comments on the commits of those branches that are not on the default branch (on GitHub, `gh api repos/<owner>/<repo>/commits/<sha>/comments`) | comments on the commits that touched `plans/<KEY>.md` (`git log --format=%H -- plans/<KEY>.md`, then the same call) |
| **Issue** | the story's comments, with the `tasks` skill's `comments` | the same |

A host or backend that lacks a source simply contributes nothing: Azure Repos has no commit comments, and the todo backend records neither authors nor times, so its notes cannot be told apart by who wrote them or when and the issue is not a source there. Use the CLI of whichever host the repository's remote points at, not the task backend's.

## What counts

**Feedback** is anything in those sources written by someone other than you — not the account you push and comment as on the repository host, and not your account on the task backend. An approval is not feedback, and neither is the comment that comes with it.

A **review that requests changes** is feedback even when it carries no text. On GitHub it is a review in the `CHANGES_REQUESTED` state. Azure Repos has no such review: a reviewer votes *Waiting for author* (−5) or *Rejected* (−10) instead. Each vote is recorded as a system thread of the PR whose `CodeReviewThreadType` property is `VoteUpdate`, with `CodeReviewVoteResult` holding the vote (`az devops invoke --area git --resource pullRequestThreads --route-parameters project=<project> repositoryId=<repo> pullRequestId=<id> --api-version 7.1`). Its `publishedDate` is when the vote was cast, so it is unaddressed by the rule below like any other feedback. A vote with no comment of its own asks for the changes the reviewer's comments in that PR describe.

Feedback is **unaddressed** when it is newer than both:

- **the last change to the work** — the latest commit on the branch a PR or commit comment belongs to, or for an issue comment the latest commit across the story's branches; for a plan, the latest commit that touched `plans/<KEY>.md`. On a story's branch, leave out the commits that answer no feedback: merges, and the ones that only got a stuck PR moving again (`revise-story` marks them with an `Unblocks-PR` trailer): `git log -1 --first-parent --no-merges --invert-grep --grep='^Unblocks-PR:' --format=%cI origin/<default>..origin/<branch>`;
- **your last reply in the same place** — the same PR, the same commit, or the issue. A `**Blocked**` note is not a reply: it reports the story's state.

The second condition is what lets a revision answer a point without changing anything: the reply is pushed nowhere, and without it that point would look new forever. So a revision replies where the feedback was left.

Feedback that is newer than the last change but sits in a place you never replied in is unaddressed, even when you answered the same point elsewhere — reply in each place.

**Compare instants, not clock readings.** The sources give their times in different zones: the hosts' APIs in UTC (`...Z`), git in the committer's local time with an offset, a task backend in its account's or project's zone. Convert every time to UTC before comparing it with another, "now" for the quiet period included. Take commit times with their offset (`git log --format=%cI`), never in a format that drops it. Read a time that carries no zone or offset in the zone its source uses. When that zone cannot be known, count the feedback as unaddressed: answering a point twice costs a reply, while a reply missed because a local time was compared with a UTC one leaves a reviewer waiting.

## Is the round over

A reviewer often leaves comments one at a time, and every revision push re-runs CI, so a revision should start once the reviewer has finished. The **round is over** when the newest unaddressed feedback is older than `review_quiet_period` from config. A missing key means 15 minutes, and `0` means no wait. An unaddressed review that requests changes (above) also ends the round, because the reviewer has said they are done.
