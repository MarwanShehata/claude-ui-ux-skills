---
name: lean-ux
description: Use when deciding what to build or change next, when a redesign is being planned without evidence, when writing hypotheses and success signals, or when choosing the smallest experiment to test an assumption. Turns opinions about a UI into testable bets.
---

# Lean UX

Progress is validated learning, not shipped output. Decide what you believe, test the riskiest belief cheaply, then build.

## Frame the work as outcomes

- Start from the outcome (a user behaviour that changes), not the deliverable ("redesign the pricing page" is output).
- Write the hypothesis: "We believe that [change] for [these users] will achieve [outcome]. We will know we succeeded when [signal] moves from X to Y by [date]."
- Name the assumptions behind it and rank them by risk times uncertainty. The riskiest one gets tested first.
- Write down what would make you abandon the idea before you start, so the result cannot be rationalised afterwards.

## Test the smallest thing

- Choose the cheapest experiment that can falsify the riskiest assumption: a landing page, a clickable prototype, a concierge test done by hand, a wizard-of-oz fake, a five-user test, an A/B test on a live page.
- Match the method to the question: opinions and preferences come from interviews; behaviour comes from analytics and tests. Do not use one for the other.
- Five users for qualitative usability; hundreds of sessions for a conversion change; do not pretend a five-person test proves a metric.
- Instrument before shipping: define the event, the denominator and the window in advance.
- Small batches: ship one change, measure, then the next. Big-bang redesigns destroy your ability to attribute anything.

## Collaborate and cut

- Involve design, engineering and the business in the same room on the same artefact; handoffs create assumptions.
- Run short design studios on the problem, not on the solution.
- Prefer the smallest interface that delivers the outcome: fewer fields, fewer steps, fewer choices, fewer features.
- Kill features that do not move the outcome. A feature nobody uses is a maintenance cost and a distraction.
- Revisit after launch: what did we learn, what do we keep, what do we delete.

## Evidence hygiene

- Distinguish what users say from what they do; weight behaviour higher.
- Do not generalise from one loud user or from your own use of the product.
- Record the result of every experiment, including the failures, or you will re-run them.
- Beware vanity metrics (page views, signups with no activation); pick the signal closest to the value the user gets.

## Review checklist

- [ ] Is this framed as an outcome with a measurable signal, not as a deliverable?
- [ ] Have I written the hypothesis and the assumptions down?
- [ ] Is the riskiest assumption the one being tested first?
- [ ] Is this the smallest, cheapest test that could prove me wrong?
- [ ] Is the method matched to the question (behaviour vs opinion)?
- [ ] Is instrumentation defined before shipping, with denominator and window?
- [ ] Am I shipping one change or many at once?
- [ ] What will I delete if this does not move the signal?

## Common fixes

- Redesign with no evidence: run a five-user test on the current version first; you will find the real problem in a morning.
- Endless debate about a layout: pick the two candidates, put both in front of users or in a test, decide on the signal.
- Feature creep: list what each feature would change in the outcome metric; cut the ones with no answer.
