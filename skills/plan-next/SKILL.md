---
name: plan-next
description: Run one planning iteration of the microfactory — claim the next planning-eligible issue from the configured backend, explore the codebase, write plans/<KEY>.md, push it, and put the issue up for plan review. Hands stories whose plan was sent back — or, with auto_revise_plan on, plans awaiting review with unaddressed feedback — to revise-plan. Intended as a /loop target (e.g. /loop 10m /microfactory:plan-next); also takes an optional issue key to plan a specific issue.
---

# Plan the next issue

One planning iteration: claim → explore → write plan → push → request review. Do **not** implement anything in this mode.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop.

Load the `tasks` skill for all task operations below; each is one of its subcommands.

## 2. Prepare the working tree

Plan in the checkout as it is. It is often shared with an implementer session or a person, so it may have uncommitted changes or be on another branch. Neither stops planning. Planning never stashes, resets or switches branches, and never commits anything but the plan.

- `git fetch origin`. When the checkout is on the default branch, also pull it (`git pull --no-rebase`). A pull that fails because of local changes is not fatal: warn and continue with what is there.
- If the checkout is not on the default branch, or has uncommitted changes, warn: name the branch and the changed files. The code you explore then includes work that is not on the default branch, but the plan still describes a change to the default branch. Do not build on that work as if it were there. Where it matters, read the default branch's version of a file (`git show origin/<default>:<path>`), and say in the plan's **Risks / Edge Cases** which branch and uncommitted changes it was written next to.
- Then, after the pull, so that a change to the override files that was just merged applies to this iteration, read the project's overrides.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/plan-next.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## plan-next` section (the heading matched ignoring case and backticks), and `plan-next.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that planning implements nothing and commits nothing but the plan, keeping the state of work only in the task backend, and never writing a secret anywhere.

## 3. Claim an issue

- **No argument**: with `auto_revise_plan: true`, first look for a plan to revise (*Plans to revise*, below). Otherwise, or when there is none, check the planning limit (below), then claim the next planning-eligible issue with the `tasks` skill's `claim planning`. If there is no eligible issue, say "No planning work available." and end the iteration — the loop cadence handles waiting.
- **With an issue key argument**: `claim planning <key>` — view that issue, assign it to yourself, and transition it to `Planning` (best effort) instead of searching.

**Check the planning limit** when `max_planned_ahead` is set in config and no issue key was given. Count the plans waiting with the `tasks` skill's `count awaiting_plan_review plan_approved`: plans a human has not reviewed yet, and approved plans no implementer has picked up. Each of them goes staler with every commit to the default branch. When the count is at or above the limit, say "Planning paused: N plans waiting (max_planned_ahead: M)." and end the iteration, as when no work is available. A missing key means no limit. An issue key given as an argument is a person's explicit request and skips the check.

The limit is soft: sessions planning concurrently can each count N−1 and claim, overshooting by up to the number of planner sessions. That is accepted; do not re-count after claiming.

**Plans to revise.** With `auto_revise_plan: true`, a plan awaiting review that has drawn feedback does not wait for a human to send it back. List the candidates with the `tasks` skill's `find plan-review`. Taking them best first, check each one with the `review-feedback` skill for `plan <KEY>`, which reads the issue's comments, the plan's commits' comments and any PR that changes the plan. Claim the first story that has unaddressed feedback and whose review round is over (as `review-feedback` reports it) with `claim planning <key>`. If that claim fails because another worker won it, go on to the next candidate. A plan whose round is still open is skipped, and a later iteration takes it up with all of its feedback at once. Plans with no unaddressed feedback are left alone: the review is still pending, and approving is a human's call. A missing `auto_revise_plan` key means **false**, so a plan is revised only after a human sends it back.

Revisions come before new plans: a plan in review is closer to done, and a reviewer who has just commented is waiting for the answer. They also come before the planning limit, which they cannot raise: a plan being revised is already counted as waiting.

**Read the complete issue** the claim returned (the `tasks` skill's *The complete item*), not just its title and description. Acceptance criteria and the project's other content fields are requirements, as binding as the description. Look at the parent when the issue leans on it for context. Download the attachments that bear on the change — mockups, screenshots, specs — into a temporary directory outside the checkout and look at them. They never go into the repository, so the plan says what in them matters.

**Then read the issue's comments** with the `tasks` skill's `comments`. Refinement happens in the thread, not in the issue body — `refine-story` posts questions there and the product owner answers beneath them, so the thread is part of the specification. See *Reading a refinement thread* at the end of this skill.

**Get context.** A story planned as if it were the last can pick a design the next story has to undo, or duplicate one already planned. Read four kinds of neighbour:

- **The parent.** When the issue is a child of a larger story, feature or epic, read the parent to see how this issue fits into it.
- **Behind it: the plans in flight.** These are the stories with a plan that is not implemented yet. They are changes that land before this one. List them with the `tasks` skill's `list in awaiting_plan_review plan_approved`, leave out this issue, and read each one's `plans/<KEY>.md` in full from the default branch (`git show origin/<default>:plans/<KEY>.md` when the checkout is elsewhere). An item without a plan file has nothing to read. When there are more than about ten, read the **Summary** and **Files to Change** of each, and the rest only of those that touch what this issue touches.
- **Beside it: the work in review.** These are stories already implemented on a feature branch that is not merged yet, so they land before or alongside this one. List them with `git branch -r --no-merged origin/<default> --list "origin/feature/*"` (after step 2's fetch), leave out this issue's own branches, and take each one's changed files with `git diff --name-only origin/<default>...<branch>`. Only the file lists for now; step 5 reads the diffs that matter.
- **Ahead of it: the next stories.** These are the first `plan_lookahead` items of `tasks find planning` and of `tasks find implementation`, leaving out this issue. Read only the title and description `find` returns and do not `view` each, so the cost stays bounded. A missing `plan_lookahead` key means 5, and 0 turns the lookahead off.

Use them to choose a design that builds on the plans in flight and the work in review rather than around them, and leaves room for what is coming. Name the dependencies and the files this plan shares with another in the plan's **Context** and **Risks**. Never design for a future story: doing so is speculative generality, and that story may change or never come.

**If the story already has a plan** — `plans/<KEY>.md` exists on the branch plans are published to — it was sent back from review: load the `revise-plan` skill and follow it instead of the steps below.

## 4. Analyze the change

Before writing the plan, explore the codebase to understand what the issue touches and do the analysis the change calls for. Depending on the nature of the issue:

- **UI feature** — run the relevant part of the application and take screenshots of the affected screens, then decide on the best UX/UI approach based on what already exists.
- **Database changes** — look at the existing schema and the rationale behind it before proposing modifications, so the change stays consistent with current design.
- **Software design changes** — when the change requires altering the application's design, evaluate the pros and cons of the candidate approaches and pick one deliberately.
- **Architectural changes** — when the change involves significant alterations to the system's architecture (e.g. introducing 3rd party libraries, new microservices or 3rd party services) carefully research the alternatives with pros and cons of each approach before deciding on the best path forward. One should be pre-selected, but the plan reviewer should see the alternatives and be able to redirect to a different choice if necessary.
- **The same behaviour in more than one place** — when the change implements one behaviour on several platforms, in several services or in several copies of the same logic, list its rules up front, one sentence each ("a refused save leaves no failure notice"), with the file and function planned for it on each side and any deliberate difference with its reason. The implementer builds the second side from the first side's code and this list, and keeps it as the parity table (`implement-next`, *Implement*); prose that describes the behaviour once leaves each copy to its author's assumptions.
- **Clients already deployed** — when the change alters something other code already in use consumes (an endpoint, a message, a schema, stored data, a file format), find who consumes it: older versions of an app still installed, browser tabs left open across a deploy, other services. Say what each does with the changed behaviour and how it keeps working — or why it need not.
- **Anything else** — do whatever additional analysis you deem necessary to plan the change well.

Fold the conclusions of this analysis into the plan below (in the Summary, Risks and Parity sections as appropriate).

## 5. Write the plan

Write `plans/<KEY>.md` with these sections:

- **Summary** — what the issue asks for
- **Context** — current mechanisms relevant to the issue and relation to other plans
- **Choices** — the chosen approach and any design/architecture alternatives considered with pros and cons. For an issue labelled `make-alternatives`, name the two or three approaches worth building and pre-select none: `implement-alternatives` builds each of them
- **Files to Change** — concrete files, with functions to modify or add in each
- **Risks / Edge Cases** — risks, edge cases, dependencies, and what clients already deployed do with the change (step 4)
- **Parity** — only when the same behaviour lives in more than one place: the rules from step 4, one row each

The plan must be executable by another agent with no context beyond the repo and the plan itself.

**Check for overlaps.** Compare **Files to Change** with the files each plan in flight lists in its own **Files to Change**, and with the files each branch in review changes. For each overlap, read what the other change does in those files (its plan, or `git diff origin/<default>...<branch> -- <files>`) and make the plan build on it: describe those files as they will be once the other change lands, name that story in **Context**, and say in **Risks** which of the two has to land first and where they will conflict. An overlap does not stop planning, and the plan never takes over the other story's work.

## 6. Publish and request review

1. Commit **only** the plan file (`Add plan for <KEY>`) to the default branch, or to the branch a `plan-next` override names, and push it. Nothing else in the checkout goes into the commit, except the item itself on the `todo` backend (below).
   - **The checkout is on that branch:** `git commit -m "Add plan for <KEY>" -- plans/<KEY>.md` commits that path alone, whatever else is staged or modified. Push; if the push is rejected, `git pull --no-rebase` and push again.
   - **The checkout is on another branch:** commit without switching, so the checkout's branch, index and files stay as they are. Build the commit on `origin/<branch>` with a temporary index: point `GIT_INDEX_FILE` at a scratch file, then `git read-tree origin/<branch>`, `git update-index --add --cacheinfo 100644,<blob>,plans/<KEY>.md` (the blob id from `git hash-object -w plans/<KEY>.md`), `git write-tree`, `git commit-tree <tree> -p origin/<branch> -m "Add plan for <KEY>"`, and `git push origin <commit>:refs/heads/<branch>`. If the push is rejected, fetch and start again from `read-tree`. Then delete the local `plans/<KEY>.md`: the plan now lives on that branch, and an untracked copy would block a later checkout or pull of it.
2. Comment on the issue with a link to the plan file (derive the blob URL from the git remote when it is a GitHub repo; otherwise mention the repo path `plans/<KEY>.md`).
3. Transition the issue to `Awaiting Plan Review`.

Steps 2–3 are best effort: if they fail, warn and finish — the pushed plan is the important artifact.

**On the `todo` backend, do steps 2–3 before step 1**, and commit the item with the plan. Its claim, note and status are edits to the TODO file, so they are not visible to anyone until they are pushed. The item's *block* is its line plus the indented note lines beneath it. Only that block goes into the commit; other edits to the file stay out.

- **On the target branch:** if the item's block is the only local change to the TODO file, add the file to the commit (`git commit -m "Add plan for <KEY>" -- plans/<KEY>.md <todo-file>`). If the file has other local changes, leave it out and warn that the item's status is only in the checkout.
- **On another branch:** add a second entry to the temporary index. Its content is `origin/<branch>`'s version of the TODO file with the item's block replaced by the checkout's block. Leave the checkout's TODO file as it is, because it is what the next iteration reads. A human reviews the plan and transitions the issue to its approved status — `Plan Approved`, or whatever `statuses.plan_approved` names on Jira and Azure DevOps — (or edits the plan); `implement-next` picks it up from there.

Handle **one issue per iteration**.

## Reading a refinement thread

`refine-story` never edits the issue — it only comments — so an issue whose body still reads as vague may already have been settled in its thread. Its comment opens with the marker line `**Refinement questions**` and closes with a `_Posted by microfactory refine-story…_` footer. Everything between the two is what was asked; everything after the footer is somebody's reply. Rely on the marker rather than on comment authorship — the todo backend records no authors, and on a shared project a reply may come from any account.

Resolve the thread like this:

- **An answer wins.** Replies are terse (`1: yes`, `2: b`) and refer to questions by number. Where free text contradicts the options that were offered, follow the free text — the human is right.
- **An unanswered question takes the default stated in the question.** Silence was declared a safe answer when it was asked.
- **A "Taken as given" line nobody corrected stands** as a statement about the product.
- **A deferred review finding is a requirement.** A comment opening with the marker line `**Deferred review finding**` was left by another story's review (`review-code`): a problem that story handed to this one. Plan and build its fix as part of this story — unless the PR the note names was closed without merging, in which case the change it came from never landed and the note is void. A merged PR, or one still in review, counts: building the fix early costs less than losing it.
- **Ignore other factory comments** — plan links, blocked notes, PR URLs, and any `**Iteration note**` comments left in older threads before iterations began writing what they learned into the project's own files. They are not requirements; where one disagrees with the thread's answers, the answers win.

Nothing removes the `needs-refinement` tag automatically; a human does that when the answers satisfy them. Its presence on a claimed issue is not a reason to stop.

Write the settled answers into the plan's **Summary**, so the plan stands on its own and `implement-next` does not have to re-derive them.
