# Record what you learned

Shared steps, not a skill: the last step of `implement-next`, `revise-story` and `implement-alternatives`.

**You need:** a finished iteration, blocked ones included, and what diverged from what it expected.
**You hand back:** nothing, or an edit to the project's own files, committed with the change it came from.
**Never here:** write to the issue, or change the story's status.
**Overrides:** `implement-next`'s apply to this step; the calling skill's own win.

## Record what you learned

An iteration that went as predicted records nothing — finish and stop. But when it diverged from what the issue, the thread or the plan led you to expect, that divergence exists nowhere but in your context right now, and the next iteration starts cold. Write it where it will be read again.

**Nothing goes on the issue.** The backlog is a progress indicator, not a filing cabinet; a comment there is read once, by nobody. Route what you learned by its shape:

| What you learned | Where it goes |
|---|---|
| A durable fact about this project, short and relevant to any future change | `CLAUDE.md` — or `AGENTS.md`, whichever the project uses |
| A procedure — how something is done here, in steps | a new skill, whose `description` names when to use it |
| Reference material too bulky for either | `docs/LESSONS-<subject>.md`, pointed at from whichever file above names the trigger |
| A judgement about what ought to change | `docs/LESSONS.md` |

Four rules make this safe to do unattended:

- **Facts go to the instruction file; judgements go to `LESSONS.md`.** A fact is something a future agent could verify in the repo — this build needs that step, that module contradicts the convention it documents. A judgement is what *should* be true. You have seen one iteration, which is not enough to set policy, so write what you found and leave what to do about it to a human.
- **Integrate, do not append.** A fact belongs in the section that already covers its subject, in a line or two of the surrounding prose. No `## Lessons` heading, no dated entries, no issue keys — git already records when and why. If it cannot be said that briefly inside prose that already exists, it is not a fact yet; it is a judgement.
- **Read the destination first, and say nothing if it is already there.** This is what stops a standing condition — an environment that cannot run subagents, a service unavailable in this checkout — from writing the same thing every iteration for as long as the condition lasts. Recurring is not the same as new.
- **Not about this diff, and not about this session.** The commit records the diff. Where you happened to be running is a fact about the environment, not about the project, and belongs in neither destination.

When a `LESSONS-*.md` file is the destination, the pointer to it must name the **situation**, not the topic: "when changing a config key, read `docs/LESSONS-config.md` first" gets followed; "see `docs/LESSONS.md`" does not, because nothing tells a reader when it applies.

A one-off — this plan was wrong, this story did not fit — is usually not durable and is recorded nowhere. It becomes a judgement worth writing down only once you can say it as a pattern: plans here are consistently wrong about X.

Commit what you wrote with the same change, so the lesson and the work that produced it arrive together.
