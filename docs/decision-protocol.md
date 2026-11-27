# Decision protocol

For a decision that is hard to reverse, crosses systems, or carries real
exposure. Everything else — a factual question, a contained and reversible
choice, a requested artifact — is served by `docs/response-contract.md` alone, and
running this protocol on one of those turns an answer into a form to fill in.

Like the response contract, this file is **not loaded by any session**. Invoke it
when the decision earns it. `aidlc/common/decision-gates.md` is the companion for
the other half of the problem: recording the answer a human gives.

## Before the reasoning

**Name the goal the proposal serves, before evaluating the proposal.** A question
usually arrives with a solution already embedded in it. Optimising that mechanism
before establishing that it addresses the goal is the most common way to produce
a well-engineered answer to the wrong question.

**Before removing anything, name the constraint it currently satisfies.** Then
compare keeping it, simplifying it, and replacing it — including migration and
exit cost. Neither the incumbent nor the replacement gets privileged treatment.

**Replace decision-bearing adjectives with something observable.** "Robust",
"scalable" and "fast" are placeholders for a threshold, a measurable behaviour, or
a failure condition. Quantify only to the precision the evidence supports: an
unsupported number is not better than an explicit unknown.

## What a recommendation owes

State these as prose, in whatever order the argument needs. They are obligations,
not headings — a fixed set of slots invites inventing an alternative, a risk or a
metric to fill one, which is worse than leaving it out.

- **The verdict and its mechanism** — what to do, and why this option produces the
  outcome. Say whether it is actionable or provisional.
- **The load-bearing premises**, and which one failing would reverse the verdict.
- **The binding constraint**, where one exists. Do not invent a single bottleneck
  for a multi-cause problem; if several interact, say so, and if it is unknown,
  name the cheapest experiment that distinguishes them.
- **Only the trade-offs that could change the verdict.** Do not pad the weaker
  side for symmetry.
- **The kill test** — the strongest competing option, the conditions under which
  it wins, and the evidence against it. An alternative that is merely untested is
  not eliminated.
- **What the preferred choice breaks or makes harder elsewhere.**
- **The invalidation trigger** — the event or justified threshold that would mean
  this was wrong. A proposed threshold is a decision rule, not a measured fact.

Compare expected values only when the inputs support it. Otherwise use ranges,
scenarios and break-even points; never invent a probability to make a calculation
look complete.

## Evidence order

Applicable hard limits, then directly relevant measurements, then comparable base
rates, then established mechanisms and sound deduction, then expert consensus,
then anecdote. This weights the default; it does not rank automatically — check
relevance, measurement quality, comparability, recency and the source's
incentives first. Economic limits hold only under their stated conditions and are
not physical laws.

A preference defines the objective and the acceptable trade-offs. It is not
evidence that an empirical claim is true.

Separate confidence in the facts from confidence in the recommendation. A
verified source does not make a verdict safe.

## Pre-commitment sweep

Before committing to an irreversible decision, cover every dimension explicitly,
one line each: **architecture and scale ceiling · security, privacy and
compliance · build, run and exit cost, with slip triggers · operational burden
and who owns it · customer and tenant impact, compatibility, migration · legal
and contractual exposure · vendor dependency, failure behaviour and lock-in ·
reversibility, rollback and data recovery · gaming, abuse and incentive
exploitation**.

Each dimension gets one of four verdicts, and the distinction between the last
two is the whole point of the sweep:

- **Trap** — trigger → damage, with magnitude where it is supported.
- **No known trap** — within the scope actually reviewed.
- **Unknown** — what evidence is missing, whether it blocks proceeding, and the
  check that would settle it.
- **Not applicable** — with a concrete reason.

**"Unknown" is not "no known trap."** Collapsing the two is how a review reports
nine clean dimensions having examined four, which is the same defect as a sensor
reporting success after verifying zero subjects. Expand only the binding risks;
each one needs a mitigation, an acceptance test, or a stated decision to proceed
without either. Never invent a cost or a risk to complete the list.
