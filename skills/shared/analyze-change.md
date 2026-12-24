# Analyze a change

Shared steps, not a skill: `plan-next` and `revise-plan` follow it before writing a plan, `implement-next` and `implement-alternatives` when there is no plan to follow.

**You need:** the complete specification (`read-story.md`).
**You hand back:** conclusions, for the plan or the implementation.
**Never here:** change code, commit, or change the story's status.
**Overrides:** `plan-next`'s apply to this step; the calling skill's own win.

## Analyze the change

Before writing the plan or the code, explore the codebase to understand what the issue touches and do the analysis the change calls for. Depending on the nature of the issue:

- **UI feature** — run the relevant part of the application and take screenshots of the affected screens, then decide on the best UX/UI approach based on what already exists.
- **Database changes** — look at the existing schema and the rationale behind it before proposing modifications, so the change stays consistent with current design.
- **Software design changes** — when the change requires altering the application's design, evaluate the pros and cons of the candidate approaches and pick one deliberately.
- **Architectural changes** — when the change involves significant alterations to the system's architecture (e.g. introducing 3rd party libraries, new microservices or 3rd party services) carefully research the alternatives with pros and cons of each approach before deciding on the best path forward. One should be pre-selected, but the plan reviewer should see the alternatives and be able to redirect to a different choice if necessary.
- **The same behaviour in more than one place** — when the change implements one behaviour on several platforms, in several services or in several copies of the same logic, list its rules up front as the rows of a parity table (`build-change.md`, *Implement*), with the file and function planned for each side. The project's `CLAUDE.md`/`AGENTS.md` may name the places that must stay in step. Prose that describes the behaviour once leaves each copy to its author's assumptions.
- **Clients already deployed** — when the change alters something other code already in use consumes (an endpoint, a message, a schema, stored data, a file format), find who consumes it: older versions of an app still installed, browser tabs left open across a deploy, other services. Say what each does with the changed behaviour and how it keeps working — or why it need not.
- **Anything else** — do whatever additional analysis you deem necessary to plan the change well.

Fold the conclusions of this analysis into the plan (in the Summary, Risks and Parity sections as appropriate) — or, where no plan file is written, into the implementation.
