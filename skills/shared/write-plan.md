# Write a plan

Shared steps, not a skill: `plan-next` and `revise-plan` follow it, and `implement-next` when `auto_plan` has it plan for itself.

**You need:** the complete specification, the conclusions of `analyze-change.md`, and the neighbouring plans and branches where the calling skill read them.
**You hand back:** `plans/<KEY>.md`, uncommitted.
**Never here:** implement, commit, or change the story's status.
**Overrides:** `plan-next`'s apply to this step; the calling skill's own win.

## Write the plan

Write `plans/<KEY>.md` with these sections:

- **Summary** — what the issue asks for
- **Context** — current mechanisms relevant to the issue and relation to other plans. When this change builds on another story that is not merged yet — its plan in flight or its branch in review — end the section with a `**Depends on:** <KEY>, <KEY>` line naming those stories. `work-next` reads that line to implement them first
- **Choices** — the chosen approach and any design/architecture alternatives considered with pros and cons. For an issue labelled `make-alternatives`, name the two or three approaches worth building and pre-select none: `implement-alternatives` builds each of them
- **Files to Change** — concrete files, with functions to modify or add in each
- **Risks / Edge Cases** — risks, edge cases, dependencies, and what clients already deployed do with the change (*Analyze the change*)
- **Parity** — only when the same behaviour lives in more than one place: the rules from *Analyze the change*, one row each

The plan must be executable by another agent with no context beyond the repo and the plan itself.

**Check for overlaps.** Compare **Files to Change** with the files each plan in flight lists in its own **Files to Change**, and with the files each branch in review changes. For each overlap, read what the other change does in those files (its plan, or `git diff origin/<default>...<branch> -- <files>`) and make the plan build on it: describe those files as they will be once the other change lands, name that story in **Context** and on its `**Depends on:**` line, and say in **Risks** which of the two has to land first and where they will conflict. An overlap does not stop planning, and the plan never takes over the other story's work.
