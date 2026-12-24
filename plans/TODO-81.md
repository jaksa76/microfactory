# TODO-81: reviewers report how deep they went, and a coverage critic names what the review missed

## Summary

Today a `review-code` reviewer hands back findings and the convention files it read, nothing more. A
review that comes back empty is taken as clean, but an empty list can mean two things: the reviewer
looked everywhere and found nothing, or it looked at a third of the change. Nothing tells them apart.
In the analysis of a client project's feature, each review ran
4–11 minutes over 3,800–7,700 diff lines. 22 real bugs went to the human reviewers, and several sat
in code that no reviewer traced.

This item adds two things:

1. **Every reviewer reports its depth.** Besides findings, a reviewer reports:
   - **checked**: what it checked and found fine, one line each;
   - **not checked**: what it could not check, and why;
   - **ran**: builds and tests it ran, with their results;
   - **rules read**: already asked for today.
2. **A coverage critic.** After the first pass's reviewers report, one fresh agent reads the
   change and those reports. It names the gaps that could hide a defect, for example:
   - a changed file or behaviour no reviewer covered;
   - a reader or caller nobody traced;
   - a claim that was assumed and not checked;
   - a test nobody ran.

   One more fresh reviewer then reviews those gaps. What still can't be checked goes into a new
   **Not checked** review section, so the human reviewer knows what nobody looked at.

Two rules go with it:

- A reviewer that returned no report is re-run, not taken as clean.
- An empty result is checked for depth before anyone trusts it. The critic does this: it is told to
  treat a shallow reviewer with no findings as a gap.

## Context

- `skills/review-code/SKILL.md`:
  - *The form of a finding* (in *Run the review*) asks only for the convention files read.
  - *Wait for the findings* makes all findings arrive before the commit.
  - It runs one pass. Every pass is the same review of the whole change.
- `skills/shared/build-change.md`, *Review the code*, owns the loop. *Run the passes* runs up to `review_passes`
  passes (2 by default) and stops at a clean one. *Review sections* defines what goes in the PR: **Open review
  findings**, the parity table and **Review findings not fixed**. `implement-next`, `revise-story`,
  `implement-alternatives` and `fix-pipelines` all take the sections from there.
- **Depends on TODO-80.** That item adds *Verify the findings* (skeptics) after *Wait for the
  findings*. The coverage step goes between the two, so that findings from the gap reviewer are
  verified like every other finding.
- **The client project whose review inspired this.** Its `docs/review/scripts/review-workflow.js` already has this
  critic. Its reviewers already report `checked`, `not_checked`, `ran` and `rules_read`, and its
  `method.md` step 6 has the depth rules. Under microfactory, though, it runs the subagent path,
  where no critic runs and the implementer does the depth check.
- With the cold review off, or without separate agents, the implementer reviews alone. A critic
  needs an independent agent just as the reviewers do.

**Depends on:** TODO-80

## Choices

**The critic runs in the first pass only.** The gaps it raises get reviewed, and their findings are
fixed. The next pass then checks those fixes like any others, unless `review_passes` is 1. A critic in
the last pass would raise findings that no later pass could check. Running it once also keeps the cost
fixed, whatever `review_passes` says.

A later pass still reports depth, and a reviewer with no report is re-run there too. It is also given what
the earlier passes could not check, so it can try again.

**A clean pass is one that was also covered.** The loop stops at a pass that finds nothing. For the first pass
that now means nothing from its reviewers and nothing from the gap reviewer.

**Gaps go to one more reviewer, not to the implementer.** The monorepo has the driver check the gaps
itself. Here that would be the implementer looking at the places nobody looked, which is exactly
what the cold review avoids. So one more fresh reviewer is launched:

- it gets the same brief and inputs as the others, plus the critic's gaps;
- the gaps are framed as questions ("check whether…"), never as conclusions;
- there is one round, with no critic of the critic.

Its findings join the rest. What it reports as not checked goes into the **Not checked** section.

**Not checked becomes a review section.**

| Mode | Where it goes |
|---|---|
| Feature-branch | The PR description, after **Review findings not fixed** |
| Direct | The commit message body |

Each entry says what wasn't checked and why: no Docker here, a service that can't run locally, a
third-party component with no source. The mechanical checks that couldn't run already go in the
report (*Run the mechanical checks*), and they move here too, so a person sees every unchecked area
in one place. The heading is left out when it would be empty.

**A reviewer with no report is re-run once.** If it fails again, the implementer reviews that lens
itself and says so in the report. This is the same fallback as "the environment cannot run a
separate agent".

**Order and latency:**

1. Reviewers.
2. Coverage critic. Skeptics (TODO-80) may already start on the reviewers' findings while it runs.
3. Gap reviewer.
4. Skeptics on the gap reviewer's findings.
5. Hand back.

Everything is still in before the pass hands back.

**A project's own coverage pass counts.** If the project's review already ran an independent critic
over its reviewers' depth reports, this step uses its gaps and does not run a critic again. The gap
reviewer still runs if those gaps were not reviewed.

Alternatives considered:

- **Depth reports only, no critic.** It is the cheapest, but an agent then has to read the reports,
  and with no critic that agent is the implementer.
- **The critic's gaps go straight into Not checked, with no gap reviewer.** That is cheap and honest,
  but it hands a person work a fresh agent could do in minutes.
- **A critic in both passes.** Covered above: the second pass would raise findings that nothing
  checks afterwards.

## Files to Change

| File | Change |
|---|---|
| `skills/review-code/SKILL.md` | *The form of a finding*; a new step *Check the coverage* between *Wait for the findings* and *Verify the findings* (TODO-80); *Run the mechanical checks*; *Hand back*; the list of what the caller supplies; the frontmatter `description` |
| `skills/shared/build-change.md` | *Run the passes*: tell `review-code` which pass this is, and give it what earlier passes could not check. *Review sections*: the **Not checked** section |
| `docs/ARCHITECTURE.md` | The paragraphs on `review-code` and the review loop: the depth reports, the critic in the first pass only, and the Not checked section |

Not changed: `implement-next`, `revise-story`, `implement-alternatives` and `fix-pipelines`. They take the review
sections from `build-change.md` as a whole and do not list them.

Details for `skills/review-code/SKILL.md`:

1. ***The form of a finding*.** Besides findings, each reviewer reports checked, not checked (and
   why), ran (with results) and rules read. Say why: these show how deep the review went, and a
   reviewer that leaves them thin is treated as a gap.
2. **New step *Check the coverage*.** It covers:
   - on every cold pass: a reviewer with no report is re-run once, then reviewed by the implementer, and
     the report says so;
   - on the first cold pass only: the critic and the gap reviewer, as in *Choices*;
   - the critic's brief, which comes from the skill: the same inputs plus every reviewer's depth
     report and finding titles;
   - what counts as a gap, including a reviewer with no findings and no depth (few files read,
     nothing traced, no table for parity, no numbers for limits);
   - "none is a fine answer";
   - high effort;
   - a project's own coverage pass counts;
   - skeptics may start early, and everything is in before the pass hands back.
3. ***Run the mechanical checks*.** Checks that couldn't run also go into **Not checked**.
4. ***Hand back*.** Add what was not checked, each entry with what and why.
5. **Frontmatter `description`.** Mention the coverage critic.

Details for `skills/shared/build-change.md`:

1. ***Review sections*.** Add **Not checked** after **Review findings not fixed**. It holds what is still unchecked
   after the last pass. The present rule leaves the heading out when it is empty.
2. ***Run the passes*.** The two inputs above, and the meaning of a clean first pass.

## Risks / Edge Cases

- **Cost and latency.** Two more agents per story: the critic and the gap reviewer. Their stages are
  sequential, so each implementation takes noticeably longer. Letting the skeptics start early
  hides part of the wait.
- **A critic that invents gaps.** It is told that only gaps that matter for this change count, and
  that none is a fine answer. The gap reviewer then checks the gaps, and invented ones come back
  with nothing found.
- **Not checked filling up with noise.** Only what the gap reviewer and the mechanical checks
  couldn't do goes there, not every gap the critic named.
- **Optional with the cold review.** Like TODO-80, the step is skipped when the cold review is off.
  Re-read `review-code` and `build-change.md` end to end for sentences that assume the critic ran.
- **A place that lists review sections by name** would drop **Not checked** silently. Today only
  `build-change.md` does. Grep for `Review findings not fixed`
  again before finishing.
- **The client project:**
  - its reviewers already return the depth fields, so its reports fit unchanged;
  - its subagent path gets a critic it doesn't have today;
  - if it runs `review-workflow.js`, that critic's gaps are used and no second critic runs.

## Testing

There is no automated suite (CLAUDE.md). To verify:

- **Read-through.** Follow `build-change.md` and `review-code` with the cold review on and off, and with a project review
  that has its own critic. Check that the critic runs once (first pass, on, no project critic), and
  that **Not checked** reaches the PR description and the direct-mode commit message.
- **Todo backend end to end.** In a scratch repo, add an item whose change touches a file that a
  reader elsewhere in the repo depends on. Run `claude -p "/microfactory:implement-next"` and check
  that:
  - the critic names the untraced reader;
  - the gap reviewer reviews it;
  - the commit message carries the review sections, with **Not checked** when something couldn't
    run.
