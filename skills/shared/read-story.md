# Read the story

Shared steps, not a skill: `plan-next`, `revise-plan`, `implement-next`, `revise-story` and `implement-alternatives` read a claimed story this way.

**You need:** the item as `tasks claim` or `tasks view` returned it.
**You hand back:** the complete specification: the item with its attachments, and the settled answers of its thread.
**Never here:** claim, comment, or change the item.
**Overrides:** `plan-next`'s apply to these steps; the calling skill's own win.

## Read the complete issue

**Read the complete issue** the claim returned (the `tasks` skill's *The complete item*), not just its title and description. Acceptance criteria and the project's other content fields are requirements, as binding as the description. Look at the parent when the issue leans on it for context. Download the attachments that bear on the change — mockups, screenshots, specs — into a temporary directory outside the checkout and look at them. They never go into the repository, so the plan says what in them matters.

**Then read the issue's comments** with the `tasks` skill's `comments`. Refinement happens in the thread, not in the issue body — `refine-story` posts questions there and the product owner answers beneath them, so the thread is part of the specification. Resolve it as *Reading a refinement thread* below describes.

## Reading a refinement thread

`refine-story` never edits the issue — it only comments — so an issue whose body still reads as vague may already have been settled in its thread. Its comment opens with the marker line `**Refinement questions**` and closes with a `_Posted by microfactory refine-story…_` footer. Everything between the two is what was asked; everything after the footer is somebody's reply. Rely on the marker rather than on comment authorship — the todo backend records no authors, and on a shared project a reply may come from any account.

Resolve the thread like this:

- **An answer wins.** Replies are terse (`1: yes`, `2: b`) and refer to questions by number. Where free text contradicts the options that were offered, follow the free text — the human is right.
- **An unanswered question takes the default stated in the question.** Silence was declared a safe answer when it was asked.
- **A "Taken as given" line nobody corrected stands** as a statement about the product.
- **A deferred review finding is a requirement.** A comment opening with the marker line `**Deferred review finding**` was left by another story's review (`build-change.md`, *Fix the findings*): a problem that story handed to this one. Plan and build its fix as part of this story — unless the PR the note names was closed without merging, in which case the change it came from never landed and the note is void. A merged PR, or one still in review, counts: building the fix early costs less than losing it.
- **Ignore other factory comments** — plan links, blocked notes, PR URLs, and any `**Iteration note**` comments left in older threads before iterations began writing what they learned into the project's own files. They are not requirements; where one disagrees with the thread's answers, the answers win.

Nothing removes the `needs-refinement` tag automatically; a human does that when the answers satisfy them. Its presence on a claimed issue is not a reason to stop.

A skill that writes a plan puts the settled answers into its **Summary**, so the plan stands on its own and the implementer does not have to re-derive them.
