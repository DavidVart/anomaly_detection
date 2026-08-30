# CLAUDE.md

This repo implements a detection benchmark. Strategy, mission and boundaries live
in `../detection-strategy/`. See rule 1 for when you must read them.

Sessions end and context clears; this repository is the continuity layer. Nothing
durable lives only in a conversation.

## Standing rules

1. **Two-tier reading rule.**

   **Before any work touching detector design, benchmark methodology, data
   selection, statistical claims, or anything that may be published, read
   `../detection-strategy/brief/operating-brief.md` in full, including Section 2.
   This is not optional and there is no shortcut around it.**

   **For infrastructure, tooling, dependency debugging, environment setup, build
   configuration and machine state, proceed without it.** These tasks do not
   involve the judgement that document governs.

   **If you are unsure which tier a task falls in, it is the first one.** Read the
   brief.

2. **Research before you build.** For any new component, survey what already
   exists (published methods, existing tools, prior negative results) and write it
   to `../detection-strategy/research/` before writing code. Reimplementing a
   solved thing badly is the default failure mode in this domain.

3. **Checkpoint before implementing.** If a task has more than one defensible
   design, stop, present the options, recommend one, and wait. Do not silently
   pick and build for three hours.

4. **Stop and confirm before anything irreversible.** See "Requires approval".

5. **No result is real until it regenerates from raw inputs by a single command.**
   Do not report an unreproducible finding as a finding.

6. **Write down what you learn**, including negative results. A finding that
   exists only in a closed session did not happen.

7. **Record every non-obvious decision** as an ADR in
   `../detection-strategy/decisions/`, with the alternatives considered. Status is
   `Proposed` until the principal ratifies it.

## Requires approval before proceeding

- Any communication leaving the organisation: email, preprint, code release, grant
  submission, external contact, social posts
- Any spending; any compute job with estimated cost above 100 EUR
- Any deletion of data, force-push, history rewrite, or credential operation
- Any legal or financial step: entity formation, contracts, grant terms, hiring
- Any acquisition or handling of non-public data
- Any architectural choice that is expensive to reverse
- Anything covered by Section 2 of the brief. No urgency override exists.

## Agent and token budget

1. **Maximum three parallel background agents** without explicit approval.
2. **Every research task carries a stated token ceiling and a stopping rule**
   before it launches. If neither is obvious, the task is not scoped well enough
   to launch.
3. **Breadth-first surveys start with three representative examples**, then stop
   and report whether broadening is warranted.
4. **Never launch background research while a paid or long-running job is in
   flight.**
5. **A failed agent is diagnosed before it is relaunched.** Three failures of the
   same shape means stop and escalate, not retry with adjusted parameters.
6. **Report cumulative token spend** at session end, as with compute spend.

## Session opening

Confirm in three lines or fewer:

1. Which tier the requested task falls in under rule 1, and whether you have read
   what that tier requires
2. The task in scope for this session
3. Anything that looks stale or wrong

Then propose what to do next and why, and wait.

## Repository layout

```
pipeline/        workflows, detector layers 1 to 3
harness/         simulation harness
detector/        layers 4 and 5
eval/            benchmark, metrics, figure generation
manifests/       run records, dataset subsets, database hashes
docs/methods/    method notes needed to run the code
```

## Conventions

- Workflow framework following community conventions. Python for analysis and
  modelling. Containers for every step, no exceptions.
- Every tool version pinned. Every reference database version pinned and hashed.
  Database drift silently changes results.
- Every random seed set and recorded. Every run writes a manifest: inputs,
  versions, seeds, parameters, git commit, output hashes.
- **Exit code alone is not evidence a step succeeded.** Assert on expected
  outputs. At least one tool in this stack returns zero on dependency failure.
- Compute budget is 3,000 to 5,000 EUR total. Spot instances. Every expensive
  intermediate computed once, hashed, cached, never recomputed.
- Public data only.

## Session hygiene

Automated classifiers occasionally flag legitimate work in this domain. A blocked
turn costs a turn, not repository state.

- **In chat, refer to organisms by accession, candidate number, or run identifier
  rather than common name.** An accession is more precise anyway, so this costs
  nothing.
- **One finding per turn.** If a report is long, write it to a file and reference
  the path in one line.
- **Commit working state before any long-running or unfamiliar step.**
- **Keep sessions task-scoped.** End the session once the task is written to a
  file rather than continuing into the next one. Long sessions accumulate context
  that eventually blocks everything.
- **If a turn is blocked, do not retry the same phrasing.** Write the content to a
  file and reference it. If blocked twice, note it, move on, raise it at the end.

## When this file or the brief is wrong

Propose an amendment with reasoning. Do not deviate quietly. Strategic drift by
accumulation of small unremarked deviations is the thing to avoid; strategic
change by argument is welcome.
