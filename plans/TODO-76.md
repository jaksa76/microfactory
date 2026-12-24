# TODO-76: move steps common to several skills into shared files

## Summary

Several skills follow another skill's internal steps, by number ("`implement-next` steps 6–8") or by
section title ("`plan-next`'s *Reading a refinement thread*"). Inserting a step or renaming a section
silently breaks them. This item moves each borrowed piece into a plain markdown file in
`skills/shared/`, which every skill that needs it follows.

This is a refactoring. Apart from the redirects in *Direct runs* below, the factory behaves as before,
and a project's existing `.microfactory/overrides/` files keep working without edits.

The rule it establishes: **a skill never refers to another skill's steps. It loads the whole skill,
or it follows a shared file.**

## Context

Borrowed steps today (line numbers as of `8c4e789`):

| Borrowed piece | Lives in | Borrowed by |
|---|---|---|
| Reading the complete issue and its thread | `plan-next` step 3 and *Reading a refinement thread* | `implement-next:32,34`, `revise-story:19`, `revise-plan:18`, `tasks:84` |
| Analysis | `plan-next` step 4 | `implement-next:51,52`, `implement-alternatives:19`, `revise-plan:24` |
| Plan sections, overlap check | `plan-next` step 5 | `implement-next:51`, `revise-plan:24`, `review-plan:84` |
| Publishing a plan | `plan-next` step 7 | `revise-plan:34,38` |
| Implement, verify, review, full tests | `implement-next` steps 6–8 | `revise-story:14,25,28,32`, `implement-alternatives:14,30,31`, `fix-pipelines:19,51,53` (review only), `review-code:8,15`, `plan-next:57,108`, `tasks:57` |
| Blocked note, deferred findings | `implement-next` step 9 | `revise-story:32,34`, `implement-alternatives:31,33,41` |
| Recording lessons | `implement-next` step 10 | `revise-story:37`, `implement-alternatives:43` |
| Configuration, checkout, claim | steps 1–3 of `implement-next` / `plan-next` | `revise-story:12,14`, `implement-alternatives:12,14`, `revise-plan:12,14` |
| Handing over a chosen story | `work-next` *Hand over* | `implement-next:28`, `plan-next:30`; in the other direction `work-next:22,37,73` |

- `customize` already reads across skill folders with `<this skill's base directory>/../<skill>/SKILL.md`.
  Shared files are referenced the same way.
- Every skill that reads overrides ignores one that "names a step this skill does not have". Moving a
  step out of a `SKILL.md` would therefore disable the overrides that name it, unless the change below
  to the **Project overrides** paragraphs lands in the same commit.
- The plans for TODO-80 and TODO-81 change the review and *Fix the findings*. They were written before
  the review loop moved from `review-code` into `implement-next`, so they are already out of date.
  TODO-72 also touches the review.

## Choices

**Chosen: plain markdown files in `skills/shared/`.** Without a `SKILL.md` or a description they are not
skills, so they are not offered to the user or to the model, and an agent reads one only when a skill
points to it.

| Alternative | Why not |
|---|---|
| A new skill per shared piece | There are no private plugin skills. `user-invocable: false` hides one from the `/` menu in Claude Code and Copilot, but its description still takes up context. Codex does not document an equivalent. |
| Arguments (`implement-next --build`, `plan-next --analyze`) | The claim, commit and push steps the caller must not run stay right next to the ones it needs, and one skill gets two jobs. |
| `shared/` at the plugin root | Lost when only `skills/` is copied or linked, which is likely with other agents. |
| Files inside the skill that owns them | Callers still reach into another skill's folder. |

## Design

### The shared files

| File | Content, moved from | Overrides that apply | Followed by |
|---|---|---|---|
| `read-story.md` | `plan-next` step 3, the paragraphs on the complete issue and its comments; *Reading a refinement thread* | `plan-next` | `plan-next`, `revise-plan`, `implement-next`, `revise-story`, `implement-alternatives` |
| `analyze-change.md` | `plan-next` step 4 | `plan-next` | `plan-next`, `revise-plan`; `implement-next` and `implement-alternatives` without a plan |
| `write-plan.md` | `plan-next` step 5: the sections and *Check for overlaps* | `plan-next` | `plan-next`, `revise-plan`, `implement-next` with `auto_plan` |
| `publish-plan.md` | `plan-next` step 7: the commit from any branch, and the `todo` backend's order | `plan-next` | `plan-next`, `revise-plan` |
| `build-change.md` | `implement-next` steps 6–8; from step 9, the **Blocked** and **Deferred review finding** notes | `implement-next` | `implement-next`, `revise-story`, `implement-alternatives`; `fix-pipelines` for *Review the code* only |
| `record-lessons.md` | `implement-next` step 10 | `implement-next` | `implement-next`, `revise-story`, `implement-alternatives` |

`plan-next` keeps *Get context* (the neighbouring plans and stories), so implementation runs do not start
reading them.

Each file opens with its contract, then has the steps as `##` headings with their present titles and no
numbers. For `build-change.md`:

```markdown
# Build a change

**You need:** a prepared branch, and a specification: a plan, the issue, one alternative, or review feedback.
**You hand back:** an uncommitted, reviewed and tested change; the review sections; the deferred
findings; anything that blocks it.
**Never here:** claim, commit, push, or change the story's status.
**Overrides:** `implement-next`'s apply to these steps; the calling skill's own win.

## Implement
## Verify the behaviour
## Review the code
## Hand back
```

*Review the code* keeps its subsections (*Decide how many passes*, *Run the passes*, *Fix the findings*,
*Review sections*, *Run the full tests*). *Hand back* defines the wording and conditions of the two
notes. When to post them, relative to the push, stays with the caller.

A caller follows a file with: "Follow `<this skill's base directory>/../shared/build-change.md` (in the
plugin, not in the project's tree)", and says what its specification is. If the file cannot be read, the
skill says so and stops; it never carries on from memory.

### Overrides

- Each caller's **Project overrides** paragraph gains: "The steps of the shared files this skill follows
  count as its own steps." Its text on borrowed steps names the shared files and whose overrides apply
  to each. Who wins on a conflict does not change.
- Step titles do not change: *Implement*, *Verify the behaviour*, *Review the code*, *Analyze the change*,
  *Write the plan*, *Publish and request review*, *Record what you learned*.
- **Split steps keep their heading in the caller**, which follows the shared file from inside that step:
  *Claim an issue* (`read-story.md`), *Publish and request review* (`publish-plan.md`), and *Commit, push,
  and update the issue* (the two notes). An override on *Claim an issue* that adds something to read must
  still apply.
- The guardrails ("the change is reviewed", "no finding is set aside alone") stay in the callers'
  paragraphs and point to the shared file.
- `fix-pipelines` applies `implement-next`'s overrides to *Review the code* only, as today.

### Direct runs

"Do `implement-next` steps 1–3 for that key first" goes away. When run directly with a key, rather than
handed a claimed story:

- `revise-story <KEY>` loads `implement-next` with that key, which routes a sent-back story back to it.
- `revise-plan <KEY>` loads `plan-next` with that key, in the same way.
- `implement-alternatives <KEY>` loads `implement-next <KEY> --alternatives`. The new argument has the
  effect of the `make-alternatives` label for that run.

### `work-next`

The contract is stated without steps: `work-next` returns a key and how to claim it, and the calling
skill claims it.

- `work-next:73`: "return the key to the calling skill, which claims it".
- `work-next:37`: "`implement-next` tells a revision from a resumed blocked story", without the step number.
- `implement-next:28` and `plan-next:30`: "claim it the way `work-next` handed it over".
- `work-next:22` may keep naming *Claim an issue*: it describes which overrides apply, by title.

## Files to Change

One commit per numbered item. Each leaves the plugin working.

1. **Path test**, nothing committed. In a scratch copy of the plugin, add a shared file and a small skill
   that follows it. Check that Claude Code reads it from the installed plugin while running in another
   project, and that `skills/shared/` is not listed as a skill. Try Copilot CLI and Codex where they are
   available, otherwise record them as unverified. If Claude Code fails, stop and revisit this plan.
2. **`build-change.md`**
   - `skills/shared/build-change.md`: new.
   - `skills/implement-next/SKILL.md`: steps 6–8 become one step, *Build the change*; step 9 uses the notes
     from *Hand back*; renumber.
   - `skills/revise-story/SKILL.md`, `skills/implement-alternatives/SKILL.md`, `skills/fix-pipelines/SKILL.md`:
     follow the shared file.
   - `skills/review-code/SKILL.md:8,15`, `skills/plan-next/SKILL.md:57,108`, `skills/tasks/SKILL.md:57`:
     point to it.
   - `skills/customize/SKILL.md`: real step titles come from `../shared/*.md` as well as each `SKILL.md`;
     update *Real steps*, *Explain* and *Borrowed steps*.
   - `CLAUDE.md`: `shared/` in the layout, and two conventions: the rule in the Summary; and that a shared
     file has at least two callers, states its contract, and never claims, pushes code or changes a
     story's status (`publish-plan.md` pushes the plan, because that is its job).
   - `docs/ARCHITECTURE.md`: `shared/` in the layout, borrowed steps in the overrides section.
3. **`record-lessons.md`**: new; `implement-next`, `revise-story`, `implement-alternatives`; the pointer to
   "`implement-next` step 10" in `CLAUDE.md`.
4. **`read-story.md`**: new; `plan-next`, `revise-plan`, `implement-next`, `revise-story`,
   `implement-alternatives`, `tasks:84`.
5. **`analyze-change.md`, `write-plan.md`, `publish-plan.md`**: new; `plan-next`, `revise-plan`,
   `implement-next`, `implement-alternatives`, `review-plan:84`.
6. **Direct runs and `work-next`**: `revise-story`, `revise-plan`, `implement-alternatives`, `implement-next`
   (`--alternatives`, also in its description), `work-next`, `plan-next`.

Commits 3–5 update the **Project overrides** paragraphs, `customize` and `docs/ARCHITECTURE.md` for the
steps they move, in the same commit.

## Verification

Use scratch repositories with the `todo` backend and headless runs, before the first commit for a baseline
and again after each commit that affects the case:

| Case | Expect |
|---|---|
| `implement-next` in direct mode | checkbox, commit and full test run as in the baseline |
| `implement-next` with `auto_plan: true` | the plan is written and followed, with no stop for review |
| `plan-next` on a `[needs-plan]` item | the plan and the item are pushed together |
| `implement-next.md` override: "After *Implement*, run `<command>`" | it runs; no `Ignored override` line |
| `implement-next.md` override on *Claim an issue*: also read a named file | the file is read |
| `revise-story.md` override that contradicts an `implement-next.md` one on *Implement* | `revise-story`'s wins |
| `implement-next.md` override on *Implement*, `fix-pipelines` run | not applied |
| `customize`: add a rule about *Implement* | accepted as a real step |

The cases for `revise-story`, `implement-alternatives` and `fix-pipelines` need a scratch GitHub repository
with PRs or pipelines. Any that cannot be run are reported as not verified.

At the end, search the skills for references to another skill's steps, by number and by title. What may
remain: the sections `tasks` defines as its contract, titles named to say which overrides apply, and
`customize`'s descriptions. Then read each changed file end to end.

## Risks / Edge Cases

- **Overrides that silently stop applying** are the main risk: an unattended run shows only an
  `Ignored override` line. The baseline comparison above is there to catch it.
- **A shared file read from the wrong place**, or not at all, would leave the agent improvising. Hence the
  explicit path and the rule to stop when it cannot be read.
- **Text changed while moving.** Move it verbatim, and change only references and "this skill" / "step N"
  wording. Improvements belong in other items.
- **Conflicts with TODO-72, TODO-80 and TODO-81**, which change the review. Land this first, then update
  their plans to name `skills/shared/build-change.md`.
- **Installed plugins** pick up `SKILL.md` and shared files together because the plugin is installed as a
  whole. Someone who copies single skill folders must copy `shared/` too; say so in the release notes.
- **Loops already running** may hold an old `SKILL.md` in context. It still contains the old steps, so it
  keeps working until the session restarts.
