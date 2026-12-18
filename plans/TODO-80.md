# TODO-80: skeptics try to refute each review finding before it is fixed

## Summary

Today `review-code` hands a finding straight from the reviewer to the implementer, and the implementer
decides whether it is real: "the reviewer works without your context and will sometimes be wrong"
(*Fix the findings*). Two failures in the feature 18872 analysis (checkit-learning-monorepo,
`docs/review-findings.md`) come from that:

- **Waived findings.** The implementer rejected or deferred two findings that were real. Both had a
  security consequence (cause 3). The current skill no longer lets the implementer waive those
  kinds alone, but any other real finding can still be rejected by the agent that wrote the code,
  which reads it the way it meant it.
- **Bogus findings fixed.** 8 of the 22 bugs that escaped came from fixing findings. Each finding the
  implementer has to fix is a chance to break something. A finding that misreads the code costs a
  fix and a risk, and gives nothing.

This item adds a step between receiving the findings and fixing them. Fresh **skeptic** agents each
take one finding and try to refute it by reading the code. A finding they confirm is fixed or left
open for a person, and the implementer can no longer reject it alone. A finding they refute is
dropped, with the reason recorded. A finding they split on is **contested**.

The rule this enforces: **with the cold review on, a finding is set aside only by an agent that did
not write the change.**

## Context

- `skills/review-code/SKILL.md` has these steps: 1 *Decide who reviews*, 2 *Run the mechanical
  checks*, 3 *Run the first review*, 4 *Wait for the findings*, 5 *Fix the findings*, 6 *Run the
  second review*, 7 *Hand back*. Callers (`implement-next`, `revise-story`,
  `implement-alternatives`) refer to its steps by title, never by number, so a new step needs no
  change in them.
- *Fix the findings* opens with the implementer judging each finding ("a finding that misreads the
  code is not a defect"). After this change, the skeptics make that judgement and the implementer
  works from their verdict.
- *The project's own review comes first* (step 3): a project's review skill or checklists replace
  the lenses, and "everything else in this skill applies around it". checkit-learning-monorepo's
  review (`docs/review/automated.md`, run through its `.microfactory/overrides/review-code.md`)
  already refutes findings in `method.md` step 5. But it lets the driver refute them "yourself", and
  under microfactory the driver is the implementer. Its workflow script runs 2 skeptics per finding,
  but only where workflows are allowed, and microfactory doesn't allow them.
- The cold review can be off (`deep_review: false`, the `skip-review` label), or the environment may
  be unable to run separate agents. Then the implementer reviews its own change, and there is no
  independent agent to be a skeptic.
- TODO-81 (the coverage critic) builds on this step and also changes `review-code`.
- TODO-72 (use Claude's `/code-review` when available) interacts with this item: its findings would
  go through the skeptics like any reviewer's, unless it already verified them with independent
  agents (below).

## Choices

**Chosen: one skeptic per finding, and a second one only when the first refutes it.**

| First skeptic | Second skeptic | Outcome |
|---|---|---|
| keeps it | not run | **confirmed** |
| refutes it | keeps it | **contested** |
| refutes it | refutes it | **refuted** |

- A skeptic keeps a finding only when it has confirmed the failure scenario from code it read
  itself. If it is unsure, it refutes, and the second skeptic is the safeguard against a false
  refutation.
- Most findings in practice are kept by the first skeptic, so this costs about one agent per
  finding. It still gives every refutation a second opinion, which is the outcome that drops a
  finding.

Alternatives considered:

- **Two skeptics for every finding, majority decides** (the monorepo's `review-workflow.js`). It is
  the same except when the first skeptic keeps the finding and the second would have refuted it.
  The monorepo then calls the finding contested; here it is confirmed. That costs about twice as
  many agents and only moves findings from "fix" to "a person decides". The danger this item
  addresses is findings being dropped, so it leans towards keeping them.
- **One skeptic, final.** It is the cheapest, but one confused agent would drop a real finding with
  nobody checking.
- **The implementer refutes, then a skeptic checks only its rejections.** This keeps today's flow,
  but the implementer still frames every rejection, which is the bias the item removes.

**What each outcome leads to:**

- **Confirmed.** Fixed as *Fix the findings* says. In feature-branch mode it may instead be listed
  under *Open review findings* for a person, deferred to an unstarted story, or handled as
  pre-existing, exactly as today. What the implementer can no longer do is reject it.
- **Contested.** Both sides go into the finding. In feature-branch mode it is fixed or listed open.
  In direct mode the implementer decides and records the reason (the same choice direct mode
  already makes for plan defects).
- **Refuted.** Not fixed. It is listed under *Review findings not fixed* as `refuted`, one line each
  with the skeptics' reason. That keeps the existing rule that every finding not fixed is recorded
  where the human reviewer reads it, and it lets the second review contest a refutation.
- **Severity.** A skeptic may correct a finding's severity. A security consequence is still never a
  nit, and a broken written rule is still reported as broken.

**The skeptic's brief comes from the skill, like the reviewer's.** It gets the same inputs as the
reviewers (issue, thread answers, plan, diff, parity table, convention paths) and the one finding.
It gets nothing from the implementer.

It refutes the finding when any of these holds:

- the path cannot happen;
- the finding misreads the code;
- the case is already handled;
- it only prefers a design the plan or the thread settled.

"The plan says so" does not refute a finding that shows the plan itself causes the failure. Skeptics
run at high effort. All first-round skeptics are launched together, then all second-round ones
together, and every verdict is in before *Fix the findings* starts (the rule of *Wait for the
findings*).

**The second review's findings go through the same step.** That includes its `fix-incomplete`
findings and its contested decisions.

**No independent agents, no skeptics.** With the cold review off, or where agents can't run, the
implementer reviews alone, as today. The report says the skeptics were skipped along with the cold
review.

**A project's own verification counts.** If the project's review already verified its findings with
agents that did not write the change, this step does not run again: its verdicts are taken as they
are. A project review whose findings are verified by the driver (the implementer) does not count.

**No override can change the rule.** Add it to the overrides paragraph's list of what no override
can change: with the cold review on, a finding is set aside only by an agent that did not write the
change. An override that would let the implementer refute findings itself is then ignored with the
usual `Ignored override` line.

## Files to Change

| File | Change |
|---|---|
| `skills/review-code/SKILL.md` | New step *Verify the findings* after *Wait for the findings*; the overrides paragraph; *Fix the findings*; *Run the second review*; *Hand back*; the frontmatter `description` |
| `docs/ARCHITECTURE.md` | The review paragraph that starts "The implementer still decides what to act on…" (around line 128) |
| `README.md` | Line ~67 (the review paragraph): add one sentence only if it describes how findings are judged; check first |

Details for `skills/review-code/SKILL.md`:

1. **Frontmatter `description`.** Mention that skeptic agents try to refute each finding before it
   is fixed. Keep the rest, since callers load the skill by it.
2. **Project overrides paragraph.** Add the new rule to the list of what no override can change.
3. **New step *Verify the findings*** (after *Wait for the findings*; the later steps renumber). It
   covers:
   - when the step runs and when it is skipped (cold review off, no agents, the project's review
     already verified the findings independently);
   - the skeptic's brief and the refutation rules from *Choices*;
   - the table of outcomes;
   - severity correction;
   - high effort, and launching each round together;
   - that every verdict is in before fixing starts.
4. ***Fix the findings*.**
   - Replace the opening paragraph: the implementer works from the verdicts and no longer judges
     findings itself.
   - Keep "a finding is a broken rule" and the fix procedure as they are.
   - Reword the "cannot set aside alone" list for confirmed and contested findings.
   - Direct mode: the implementer decides contested findings, with the reason. "Reject it … because
     it misreads the code" becomes the skeptics' call.
5. ***Run the second review*.** Its findings go through *Verify the findings*. In its point 2
   (findings not fixed), refutations are among the decisions it may contest; a contested refutation
   is verified again by a fresh skeptic.
6. ***Hand back*.**
   - Contested findings go under **Open review findings** in feature-branch mode.
   - Refuted findings go under **Review findings not fixed**, one line each with the reason.
   - Hand back whether the skeptics ran, and why not if they didn't.

## Risks / Edge Cases

- **Cost and time.** One to two extra agents per finding, in both review passes. A big change with
  20 findings adds 20–40 agent runs, mostly in parallel. For a small change the cost is close to
  zero, since few findings means few skeptics.
- **A skeptic refutes a real finding.** The second skeptic and the second review's chance to contest
  limit this. Refutations stay visible in the PR description for a person.
- **Longer PR descriptions.** Refuted findings are one line each, under the existing *not fixed*
  heading, and no new heading is added.
- **Duplicated verification in projects with their own review.** Covered by "a project's own
  verification counts". For checkit-learning-monorepo this means:
  - its subagent path (no workflows) gets real skeptics where today the implementer may refute;
  - if it ever runs `review-workflow.js`, which has 2 skeptics, those verdicts stand and nothing
    runs twice.
  - A follow-up in that repo, outside this plan: `docs/review/automated.md` step 4 could say that
    skeptics are always agents in unattended mode, so its docs match what happens.
- **Making the step optional.** It is optional whenever the cold review is (CLAUDE.md: "making
  something optional invalidates every sentence that assumed it"). Re-read `review-code` end to end
  after the edit and check every sentence that says the implementer rejects or decides.
- **TODO-81 changes the same file.** This plan lands first. TODO-81 places its coverage step before
  *Verify the findings*, so that findings from its gap reviewer are verified too.

## Testing

There is no automated suite (CLAUDE.md). To verify:

- **Read-through.** Follow `review-code` once per configuration: cold review on, cold review off, no
  agents, a project review with its own verification. In each, check that every finding ends in
  exactly one place (fixed, open, deferred, pre-existing or refuted), and that no sentence still
  lets the implementer reject a finding alone with the cold review on.
- **Todo backend end to end.** In a scratch repo, add a `TODO.md` item whose obvious implementation
  has a real bug and a plausible false lead. Run `claude -p "/microfactory:implement-next"` and check
  that:
  - the commit message's review sections list the refuted finding with a reason;
  - the confirmed finding is fixed.
