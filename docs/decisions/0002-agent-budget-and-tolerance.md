# ADR 0002: Agent budget discipline, and tolerance derivation without technical replicates

**Status:** Accepted
**Date:** 2026-08-30
**Decided by:** Principal
**Supersedes:** §3 of ADR 0001 (tolerance source ordering)
**Context:** Session hit usage limit mid-run. Over a million tokens spent on
failed background research agents. Warm-up pipeline killed in flight.

---

## Part 1: What went wrong, and whose fault it was

The instruction in ADR 0001 §6.2 said "survey the intellectual property
assignment terms typical of unpaid visiting researcher agreements at Spanish and
EU institutions." That was underspecified by the principal: no scope, no ceiling,
no stopping rule. It was executed as a per-institution crawl across at least
eight universities and research councils in parallel, most of which failed, and
the aggregate cost exhausted the session budget and killed a paid pipeline run
that was nearly complete.

**This is not primarily an execution failure.** An instruction with no budget
attached will get whatever budget is available. The brief controls money (§8.2,
100 EUR threshold) and irreversibility, and says nothing about attention. That
gap is now closed below and should be patched into the brief as v1.1.

There is a secondary execution failure worth naming: when the research agents
failed, the response was to relaunch with "tighter scope" rather than to diagnose
why they failed. Relaunching a failing pattern is not iteration.

---

## Part 2: Agent budget discipline (new standing rules)

These apply from now and are to be added to the operating brief §6 and `CLAUDE.md`
as part of the v1.1 patch.

1. **Maximum three parallel background agents** without explicit approval.
2. **Every research task carries a stated token ceiling and a stopping rule**
   before it launches. If neither is obvious, the task is not scoped well enough
   to launch.
3. **Breadth-first surveys start with three representative examples**, then stop
   and report whether broadening is warranted. Do not enumerate a category
   exhaustively on first pass. Three Spanish institutions would have answered the
   IP question well enough to decide the next move.
4. **Never launch background research while a paid or long-running pipeline is in
   flight.** The pipeline is the thing that cannot be cheaply restarted. Research
   can always wait an hour. This rule alone would have saved the session.
5. **A failed agent is diagnosed before it is relaunched.** Report the failure
   mode. Three failures of the same shape means stop and escalate, not retry
   with adjusted parameters.
6. **Report cumulative token spend** at the end of any session involving
   background agents, the same way compute spend is reported.

### On model selection

Sessions doing hands-on work with pathogen sequence data should run on a
different model where safeguard false positives are less disruptive. Reserve the
heavier model for strategy, review and writing, where the vocabulary is lighter.
This is an operational convenience, not a boundary question: nothing in §2
changes, and if a genuine boundary issue arises it is escalated regardless of
which model is running.

---

## Part 3: Tolerance derivation, revised

**Finding accepted:** CASPER has no true technical replicates. ADR 0001 §3
source (a) does not exist and is withdrawn.

Do not substitute biological replicates from nearby dates. Those are confounded
with real temporal change in the sewershed, which is the exact signal we
eventually want to detect, so using them to set tolerance would build the
confound into the metric.

**Replacement, in this order:**

### (a) Subsampling floor, computed by us

Take the deepest available run in the comparison set. Subsample it without
replacement to the median depth of the set, repeat 50 times, recompute the target
metric on each draw. The spread across draws is the depth-driven variance of the
metric.

This is a **floor, not the tolerance.** It isolates sequencing depth and
pipeline stochasticity while sharing library prep, extraction and index state,
so it necessarily understates true run-to-run variance. Report it as a floor and
say so explicitly.

Cost is compute-only on data already downloaded. No new spend.

### (b) Analytic cross-check, from first principles

For a metric that is a ratio of read counts, derive the expected relative
standard error analytically under a counting-noise model, propagating through the
ratio. For large numerator counts this should land close to the reciprocal square
root of the count.

**The point of doing both (a) and (b) is that they should agree.** If the
empirical subsampling spread is far wider than the analytic counting-noise
prediction, something in the pipeline is contributing variance that is not
sampling, and that is a finding worth more than the tolerance number itself.
Report the comparison either way.

### (c) Published reproducibility figures for the metric class

Bounded search, three sources maximum, one agent, stated ceiling. If nothing
clean turns up in that budget, stop and say so. Do not expand the search.

### (d) The multiplier

The tolerance is the floor from (a), widened to account for the library prep and
extraction variance that subsampling cannot capture. **Propose the multiplier
with explicit reasoning. Do not present it as derived when it is a judgement.**
A documented judgement is acceptable here; a judgement dressed as a derivation is
not.

Compositional metrics and abundance metrics get separate tolerances, as before.
Prior evidence in this project already suggests composition is far more robust to
subsampling than quality-derived quantities, so expect the two to differ
substantially and say why.

### Pre-registration unchanged

The tolerance is committed to git before any comparison is run. That requirement
from ADR 0001 stands and is not affected by the change of basis.

---

## Part 4: The dependency-failure finding

`piranha 1.0.6` returning exit code 0 on missing dependencies is a silent-failure
trap. Record it in `docs/research/` as a standing hazard.

**Generalise it.** Add to the pre-flight assertions: for every containerised tool
in the pipeline, verify that a deliberately broken invocation returns a non-zero
exit code. Any tool that does not is wrapped with an output-presence assertion
before it is trusted. Exit code alone is not evidence a step succeeded.

This is exactly what G1 exists to surface, and it surfaced on the cheapest
possible run. That is the gate working.

---

## Next session

Unchanged from ADR 0001, with the research scoped down:

1. Warm-up result, run to completion, with the entrypoint fix
2. Tolerance proposal from (a) and (b), with the comparison between them
3. Nothing else

The IP survey is deferred. When it resumes it is three institutions, one agent,
one stated ceiling.
