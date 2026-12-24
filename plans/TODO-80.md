# TODO-80: skeptics try to refute each review finding before it is fixed

## Summary

Today `review-code` hands a finding straight from the reviewer to the implementer, and the implementer
decides whether it is real: "the reviewer works without your context and will sometimes be wrong"
(`skills/shared/build-change.md`, *Fix the findings*). Two failures in the analysis of a client project's feature come from that:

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
dropped, with the reason recorded. A finding they split on is **disputed**.

The rule this enforces: **with the cold review on, a finding is set aside only by an agent that did
not write the change.**

## Context

- The review is split in two. `skills/review-code/SKILL.md` runs **one pass**: 1 *Run the mechanical checks*,
  2 *Run the review*, 3 *Wait for the findings*, 4 *Hand back*. *Review the code* in
  `skills/shared/build-change.md` owns the loop: how many passes run (`review_passes`), fixing the findings
  between them, the review sections and the full tests.
- `implement-next`, `revise-story`, `implement-alternatives` and `fix-pipelines` all follow that shared step,
  so their steps need no change. Only `implement-next`'s overrides paragraph names the rule on findings.
- *Fix the findings* opens with the implementer judging each finding ("a finding that misreads the
  code is not a defect"). After this change, the skeptics make that judgement and the implementer
  works from their verdict.
- Every pass is the same review of the whole change. A later one also gets the earlier findings and what
  became of each, and may contest a decision.
- *The project's own review comes first* (in *Run the review*): a project's review skill or checklists replace
  the lenses, and "everything else in this skill applies around it". The client project's
  review (`docs/review/automated.md`, run through its `.microfactory/overrides/review-code.md`)
  already refutes findings in `method.md` step 5. But it lets the driver refute them "yourself", and
  under microfactory the driver is the implementer. Its workflow script runs 2 skeptics per finding,
  but only where workflows are allowed, and microfactory doesn't allow them.
- The cold review can be off (`review_passes: 0`, the `skip-review` label), or the environment may
  be unable to run separate agents. Then the implementer reviews its own change, and there is no
  independent agent to be a skeptic.
- TODO-81 (the coverage critic) builds on this step and changes the same two files.
- TODO-72 (use Claude's `/code-review` when available) interacts with this item: its findings would
  go through the skeptics like any reviewer's, unless it already verified them with independent
  agents (below).

## Choices

**Chosen: one skeptic per finding, and a second one only when the first refutes it.**

| First skeptic | Second skeptic | Outcome |
|---|---|---|
| keeps it | not run | **confirmed** |
| refutes it | keeps it | **disputed** |
| refutes it | refutes it | **refuted** |

"Disputed" is used rather than "contested", which already means that a later pass disagrees with what became
of an earlier finding.

- A skeptic keeps a finding only when it has confirmed the failure scenario from code it read
  itself. If it is unsure, it refutes, and the second skeptic is the safeguard against a false
  refutation.
- Most findings in practice are kept by the first skeptic, so this costs about one agent per
  finding. It still gives every refutation a second opinion, which is the outcome that drops a
  finding.

Alternatives considered:

- **Two skeptics for every finding, majority decides** (the monorepo's `review-workflow.js`). It is
  the same except when the first skeptic keeps the finding and the second would have refuted it.
  The monorepo then calls the finding contested (our disputed); here it is confirmed. That costs about twice as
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
- **Disputed.** Both sides go into the finding. In feature-branch mode it is fixed or listed open.
  In direct mode the implementer decides and records the reason (the same choice direct mode
  already makes for plan defects).
- **Refuted.** Not fixed. It is listed under *Review findings not fixed* as `refuted`, one line each
  with the skeptics' reason. That keeps the existing rule that every finding not fixed is recorded
  where the human reviewer reads it, and it lets a later pass contest a refutation.
- **A test that will not fail.** *Fix the findings* lets the implementer reject a finding when the test of its
  scenario passes and the scenario really cannot happen. That is evidence, but still the implementer's
  judgement: the finding and the test go to a fresh skeptic, whose verdict decides.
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

**Every cold pass verifies its findings.** That includes findings that a fix is incomplete, and those that
contest an earlier decision. A contested refutation is verified by a skeptic that did not take part in it.

**A pass whose findings were all refuted does not end the loop.** This keeps today's rule for a pass whose
findings were all rejected: the next pass, if `review_passes` allows one, can contest the refutations.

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
| `skills/review-code/SKILL.md` | New step *Verify the findings* between *Wait for the findings* and *Hand back*; *Hand back*; the overrides paragraph; the frontmatter `description` |
| `skills/shared/build-change.md` | *Run the passes*, *Fix the findings*, *Review sections* |
| `skills/implement-next/SKILL.md` | The overrides paragraph: it lists what cannot be set aside alone |
| `docs/ARCHITECTURE.md` | The review paragraph that starts "The implementer still decides what to act on" |
| `README.md` | The paragraph that starts "Every implemented diff is reviewed": it says which findings the implementer cannot waive alone |

Details for `skills/review-code/SKILL.md`:

1. **Frontmatter `description`.** Mention that skeptic agents try to refute each finding before it
   is handed back. Keep the rest, since callers load the skill by it.
2. **Project overrides paragraph.** Add the new rule to the list of what no override can change.
3. **New step *Verify the findings*.** It covers:
   - when the step runs and when it is skipped (a shallow pass, no agents, the project's review
     already verified the findings independently);
   - the skeptic's brief and the refutation rules from *Choices*;
   - the table of outcomes;
   - severity correction;
   - high effort, and launching each round together;
   - that every verdict is in before the pass hands back;
   - that the caller can ask for one finding alone to be verified, with a test as evidence.
4. ***Hand back*.** It now says that judging the findings is the caller's step. Replace that: every finding
   goes back with its verdict and the skeptics' reasons, refuted ones included. Say whether the skeptics
   ran, and why not if they didn't.

Details for `skills/shared/build-change.md`:

1. ***Run the passes*.** What a later pass gets includes the verdicts. "A pass whose findings were all rejected
   or deferred" also covers refuted ones.
2. ***Fix the findings*.**
   - Replace the opening paragraph: after a cold pass the implementer works from the verdicts. After a
     shallow pass it still judges the findings itself, as today.
   - Keep "a finding is a broken rule" and the numbered steps, except the sentence in step 3 on a test that
     passes (*Choices*, "A test that will not fail").
   - Reword "Some findings you cannot set aside alone": after a cold pass that is every confirmed finding.
     The present list still applies after a shallow one.
   - Direct mode: the implementer decides disputed findings, with the reason. "Plainly wrong because it
     misreads the code" becomes the skeptics' call after a cold pass.
3. ***Review sections*.**
   - Disputed findings that were not fixed go under **Open review findings** in feature-branch mode.
   - Refuted findings go under **Review findings not fixed**, one line each with the reason.

## Risks / Edge Cases

- **Cost and time.** One to two extra agents per finding, in every cold pass. A big change with
  20 findings adds 20–40 agent runs, mostly in parallel. For a small change the cost is close to
  zero, since few findings means few skeptics.
- **A skeptic refutes a real finding.** The second skeptic and a later pass's chance to contest
  limit this. With `review_passes: 1` only the second skeptic does. Refutations stay visible in the PR description for a person.
- **Longer PR descriptions.** Refuted findings are one line each, under the existing *not fixed*
  heading, and no new heading is added.
- **Duplicated verification in projects with their own review.** Covered by "a project's own
  verification counts". For the client project this means:
  - its subagent path (no workflows) gets real skeptics where today the implementer may refute;
  - if it ever runs `review-workflow.js`, which has 2 skeptics, those verdicts stand and nothing
    runs twice.
  - A follow-up in that repo, outside this plan: `docs/review/automated.md` step 4 could say that
    skeptics are always agents in unattended mode, so its docs match what happens.
- **Making the step optional.** It is optional whenever the cold review is (CLAUDE.md: "making
  something optional invalidates every sentence that assumed it"). Re-read `review-code` and `build-change.md` end
  to end after the edit and check every sentence that says the implementer rejects or decides.
- **`fix-pipelines` follows *Review the code* too.** It defers nothing and creates no tasks, so confirmed
  findings there are fixed or listed. Check that the new wording fits it.
- **TODO-81 changes the same files.** This plan lands first. TODO-81 places its coverage step before
  *Verify the findings*, so that findings from its gap reviewer are verified too.

## Testing

There is no automated suite (CLAUDE.md). To verify:

- **Read-through.** Follow `build-change.md` and `review-code` once per configuration: cold review on, cold review off, no
  agents, a project review with its own verification. In each, check that every finding ends in
  exactly one place (fixed, open, deferred, pre-existing or refuted), and that no sentence still
  lets the implementer reject a finding alone with the cold review on.
- **Todo backend end to end.** In a scratch repo, add a `TODO.md` item whose obvious implementation
  has a real bug and a plausible false lead. Run `claude -p "/microfactory:implement-next"` and check
  that:
  - the commit message's review sections list the refuted finding with a reason;
  - the confirmed finding is fixed.
