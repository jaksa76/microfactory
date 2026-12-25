---
name: implement-alternatives
description: Build two or three alternative implementations of one story, each on its own feature branch with its own PR, so a reviewer can compare them working and pick one. The alternatives come from the Choices of the story's plan, or are researched when there is no plan; typically different architectural approaches or different UX. Loaded by implement-next for a story labelled make-alternatives; also takes an issue key to build alternatives for a specific story.
---

# Implement alternatives

One story, several implementations: a reviewer compares them and keeps one. Each alternative is a complete, tested, reviewed implementation, not a sketch.

## 1. Claim

When `implement-next` handed the story over, it is already claimed and read. Started directly with an issue key, load `implement-next <KEY> --alternatives` instead: it claims the story and hands it over here, as if it had the `make-alternatives` label.

**Project overrides.** Read `.microfactory/overrides/general.md` and `.microfactory/overrides/implement-alternatives.md` from the project root: the project's own instructions for this skill. A missing file means none; never create one. What applies is `general.md`'s text before its first `##` heading or under `## all`, its `## implement-alternatives` section (the heading matched ignoring case and backticks), and `implement-alternatives.md`: on a conflict the later of these wins, and all of them win over this skill's steps. An override names a step by its title, ignoring the number; one that names no step applies throughout. The steps of the shared files this skill follows count as its own steps. Ignore an override, and say so once in your output (`Ignored override (<file>): <why>`), when it names a step this skill does not have, when it would stop the run to wait for a person (this skill runs unattended; asking in an issue comment does not stop it), or when it would weaken what no override changes here: the claim protocol (the `tasks` skill), that the change is reviewed and nothing is committed or pushed before the review's findings are all in (`build-change.md`, *Review the code*), keeping the state of work only in the task backend, and never writing a secret anywhere. `implement-next`'s and `plan-next`'s overrides were already read by `implement-next`, which every run of this skill comes through, and they apply to the steps of `build-change.md` and `record-lessons.md` (`implement-next`'s) and of `analyze-change.md` (`plan-next`'s); where they conflict with `implement-alternatives`'s, `implement-alternatives`'s win. The review pass reads its own (`review-code`).

**Shared files.** `analyze-change.md`, `build-change.md` and `record-lessons.md` below are in `<this skill's base directory>/../shared/` (in the plugin, not in the project's tree). Check that you can read them now, before changing anything. If a shared file cannot be read, say so and stop; never carry on from memory.

## 2. Choose the alternatives

- **`plans/<KEY>.md` exists:** build the approaches its **Choices** section names: the chosen one and the alternatives it weighed. Leave out an alternative the plan rejected for a reason that rules it out (it cannot meet an acceptance criterion, the project forbids the library), not merely one it liked less.
- **No plan:** follow `analyze-change.md` and research the approaches the story allows.

Build two or three that differ in what a reviewer would choose between: the architecture, the UX, the library. Variants of one design are not alternatives. If only one approach survives, say so in your report, go back to `implement-next`, and carry on there as for a story without the label, on a feature branch.

Give each alternative a short slug (`server-render`, `modal`, `inline-edit`).

## 3. Build each alternative

The `make-alternatives` label means feature branches, whatever `feature_branches` or a `skip-branch` label says: alternatives cannot be compared on the default branch. For each alternative, from the latest default branch:

1. Create `feature/<KEY>-<slug>`.
2. Follow `build-change.md` with this alternative as the plan. Its review passes get the alternative's description in place of the plan. Branches share nothing: an alternative is built as if the others did not exist.
3. Commit, push the branch, and open a PR against the default branch titled `[<KEY>] <summary> (alternative: <slug>)`. Its body references the issue, says what this alternative does differently and what it costs, carries the review sections (`build-change.md`, *Review sections*; post its deferred review findings as *Hand back* there says), and links the sibling PRs (edit the earlier PRs' bodies once the last one is open). Do not look for conflicts with the default branch before pushing: most of these PRs are closed without merging.

If one alternative cannot be completed (its tests cannot be made to pass, or its review finds something that blocks it), push its branch without a PR, and say in the issue comment what blocked it and which `needs-human` tasks it waits for. The others still go to review. If none can be completed, the story is blocked: comment the `**Blocked**` note (`build-change.md`, *Hand back*), leave the story In Progress and assigned, and check out the default branch again.

## 4. Hand over to review

1. Comment on the issue with one line per alternative: its slug, its PR, and the trade-off a reviewer should weigh. End with what to do: merge the PR to keep and close the others.
2. Transition the issue to `In Review`.
3. Check out the default branch again, so the next iteration starts from it.

Issue updates after the code is pushed are best effort: if one fails, warn and finish.

Then follow `record-lessons.md` (*Record what you learned*).
