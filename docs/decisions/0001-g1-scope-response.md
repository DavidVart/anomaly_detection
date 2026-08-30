# ADR 0001: G1 scope, pass condition, and response to the candidate survey

**Status:** Accepted
**Date:** 2026-08-29
**Decided by:** Principal
**Context:** Response to `docs/research/g1-candidates.md`

---

## Preamble

The survey did the right thing. It refused to trust the brief, verified every
citation against primary sources, and found a real error in it. That is the
behaviour the brief asks for and it should continue.

---

## 1. Candidate selection

**Primary target: Candidate 1** (the data descriptor). Agreed, for the reason
given: per-sample published values give many independent comparisons rather than
one aggregate, which is a materially stronger test.

**Before anything else:** run the ~5 EUR warm-up (Candidate 3) today. It proves
the orchestration, container and data-retrieval loop works end to end in a day,
for a rounding error of budget. Do not skip it because it feels trivial. It is
the cheapest possible separation of "the stack works" from "the science works."

---

## 2. Amended G1 pass condition

**Accepted in principle.** The reasoning holds: if upstream reference databases
move daily and the authors' production index is not published, exact numerical
reproduction is impossible as a property of the target rather than of our
competence. A gate nobody can pass teaches us nothing, and scoring it as failure
would send us fixing something that is not broken.

**But note the structure of what just happened.** You proposed relaxing the
criterion you will be judged against. That is the exact shape §8.4 warns about.
This is not an accusation, and I think your reasoning is correct here. It is a
statement that the pattern is being watched, and it will be flagged every time it
appears. Treat that as normal.

**Conditions:**

- The tolerance is set by the principal, not proposed and self-approved.
- It is committed to git before any data is touched.
- It is written up as an ADR so the reasoning survives the session.

---

## 3. Tolerance and sample count

Do not pick a number from the air. Propose one derived from a stated source, in
this order of preference:

1. Spread the authors themselves report across technical replicates
2. Published reproducibility figures for the specific metric
3. Explicit reasoning from first principles, clearly marked as such

Compositional metrics and abundance metrics do not deserve the same tolerance.
Treat them separately and say why.

Ten samples is acceptable if you show the reasoning for ten rather than thirty.
Bring the proposal, wait for approval, then run.

---

## 4. Candidate 2

**Approved in principle, not yet scheduled.** It runs *after* G1 passes, not
alongside it. Two unknowns in flight at once means debugging neither.

Split into tranches as proposed, each brought separately for approval since it
crosses the 100 EUR threshold.

Your reframing from exact reproduction to presence-versus-negative-controls at
the correct order of magnitude is the right call, and is a better experiment than
the one in the original paper.

---

## 5. Brief corrections

**Split into two changes.**

### v1.1 patch: apply now

- The six factual corrections in §3
- The pipeline convention finding in §6.1 (framework yes, nf-core no, welded to
  one cloud provider's batch service)

Changelog entry with evidence for each.

### Minor version: draft only, do not commit

§4 is not a patch. Changing how the core problem is framed is a strategy change
under §12, reviewed personally.

Draft it with these constraints:

- Lead with the §4.2 correlated-growth argument as the thesis. That was always
  the actual claim and it is untouched by the correction.
- The cited paper becomes support for layer 4, not evidence the problem is open.
  Subtracting the previously-seen fraction shrinks our haystack; it is upstream
  of our contribution, not competing with it.
- Where the claim about assembly limits at low abundance is ours rather than the
  literature's, **say so explicitly in the text.**

An unsupported claim we have labelled as ours is fine. An unsupported claim
dressed as a citation is not, and is exactly the kind of thing that ends
credibility with the audience this document exists to persuade.

---

## 6. Additional directions

### 6.1 Pipeline conventions ADR

Open it now. If the reference implementation is welded to one cloud provider's
batch service, that conflicts with the Phase 1 on-premises deployment model.
That model is a moat (§3.4), not a preference.

**Default position: portability wins over code reuse.** Argue me out of it if you
disagree, but argue explicitly rather than adopting their architecture by
inheritance.

### 6.2 Institutional affiliation

Good find, and it goes on the §11 list on a faster timeline than the co-founder
search.

**Before any approach to anyone:** survey the intellectual property assignment
terms typical of unpaid visiting researcher agreements at Spanish and EU
institutions. A university with a claim on the detector ends the company. This
is a real and common clause, not a hypothetical.

Write it to `docs/research/`. Contact nobody.

### 6.3 Pre-flight checks

The quality-string and multi-lane checks go in as **hard assertions that fail the
run**, not warnings. A warning in a log nobody reads is not a control.

---

## Next session

The tolerance proposal and the warm-up result. Nothing else.
