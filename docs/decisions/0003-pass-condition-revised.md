# ADR 0003: Pass condition premise correction — the index is not one artifact

**Status:** Proposed — correction to ADR 0001 §0, pending principal review
**Date:** 2026-08-31
**Raised by:** Principal, in response to the finding that `k2_standard_20250714`
remains downloadable
**Supersedes:** Refines ADR 0001 §0 ("G1 as written is unpassable against CASPER
data"). Does **not** change ADR 0001 §2's conclusion that an amended pass condition
is needed. Changes the reasoning underneath that conclusion.
**Context:** `docs/research/g1-candidates.md` §0; ADR 0001; ADR 0002 Part 3

---

## What happened

ADR 0001 §0 argued the amended G1 pass condition was necessary because CASPER's
reference index cannot be exactly reproduced. The argument rested on one verbatim
quote from `securebio/nao-mgs-workflow`'s `docs/reproducibility.md`:

> "even with identical parameters, it is not currently possible to fully reproduce
> a previous index if the current versions of some reference databases used in
> generating the index (e.g. Genbank, core_nt) have changed."

That sentence names two components: GenBank and core_nt. I generalised it to "the
index" as an undifferentiated whole and concluded exact reproduction was
impossible as a blanket property of the target. The principal asked me to
re-verify the premise directly rather than take SecureBio's framing on trust, and
part of it failed: the paper's own pinned Kraken2 release is still downloadable
byte-for-byte.

**This is the over-generalisation error named directly, not soft-pedalled.** A
true statement about two named components became a false statement about seven.

---

## What is actually true, verified 2026-08-31

The index is seven components, not one, and they have different archival fates.
Rows marked "verified today" were probed directly against the live source in this
session; rows marked "original survey" were confirmed on 2026-08-29 during the
candidate research and not re-checked today.

| Component | Paper's pin | Status | Verified |
|---|---|---|---|
| Kraken2 Standard | `k2_standard_20250714` | **Exact match downloadable** — HTTP 200, 76.0 GB | today, direct HEAD request |
| SILVA SSU NR99 | v138.2 | **Exact match downloadable** — HTTP 200, 201.1 MB | today, direct HEAD request |
| SILVA LSU NR99 | v138.2 | **Exact match downloadable** — HTTP 200, 70.6 MB | today, direct HEAD request |
| Human reference | GRCh38 | Stable, not date-versioned | original survey, not re-probed |
| NCBI Taxonomy | "downloaded 2025-08-25" | **Not exactly recoverable** — `taxdump_archive/` holds only monthly snapshots; nearest are `2025-08-01` and `2025-09-01` | today, directory listing |
| Virus-Host DB | "daily release, 2025-08-25" | **Not exactly recoverable** — `old/` holds numbered releases (`release205`, `release206`, …), not dated daily snapshots; the daily file is served only as a live current copy | today, directory listing |
| GenBank viral genomes | "downloaded 2025-08-25" | **Not exactly recoverable** — no dated full-snapshot archive found; only `daily-nc/` increments and current release notes | today, directory listing |
| BLAST core_nt | RUN_VALIDATION stage only | **Not recoverable** — continuously rebuilt, last rebuild 2026-08-19 | original survey |

---

## The split, and why it is not a coincidence

The two metric classes this project cares about draw from different halves of
that table.

**Compositional metrics** — rRNA fraction, and the Kraken2 domain fractions
(bacterial / viral / human / unclassified) that Candidate 1's target numbers are
built from — depend only on **Kraken2 Standard and SILVA**. Both are exactly
recoverable. For this metric class, the claim that exact reproduction is
impossible was **false**, and ADR 0001 §0 should not be read as applying to it.

**The vertebrate-virus (VV) abundance metric** depends on a custom index built
from **GenBank genomes, the Virus-Host DB daily file, and a same-day NCBI
Taxonomy dump** — three components, none of which survive as dated snapshots. For
this metric class the original argument stands exactly as written.

This split is not a convenient reading chosen after the fact. It falls directly
out of which pipeline stage consumes which database, per the brief's §4.3 layer
boundaries: layers 1–2 (deplete, translate) run on the recoverable half; the VV
index that layers 4–5 build on runs on the rolling half.

---

## The second, independent blocker

Even where the index is byte-identical, the composition metric is computed on a
per-lane subsample of roughly 1M read pairs, and the subsampling command in the
pipeline reads:

```
rseed=${randomSeed == "" ? "$RANDOM" : randomSeed}
```

No seed is published for the production runs. Two runs against an identical
index still draw different reads. This blocker is orthogonal to the
database-drift argument above — it would hold even in a world where every
reference database was perfectly archived by date.

---

## Conclusion: the pass condition holds, the reasoning under it does not

ADR 0001 §2's amended pass condition — a pre-registered statistical tolerance
rather than exact agreement — is **still correct**, but not for the reason
originally given. The reason has moved:

- **Not**, as originally argued: "the index as a whole cannot be rebuilt."
- **Now**: "the two rolling-database components feeding the abundance metric
  cannot be date-recovered, and independently, no comparison in this pipeline can
  share a subsample seed with the original run."

I want to name the shape of this correction explicitly, because it is the exact
pattern ADR 0001 §2 flagged and ADR 0002 Part 1 returned to: a conclusion must
not survive by inertia after part of its premise is checked and fails. The
premise was checked here, part of it failed, and the conclusion was rebuilt on
what remained rather than kept unchanged. If the remaining grounds had also
failed, the correct move would have been to drop the amendment and fall back to
Candidate 4 (Tisza et al., whose paper-era database is archived on Zenodo with a
DOI) — already named in ADR 0001 §4 as the control experiment for exactly this
contingency.

---

## Consequence for the tolerance work (ADR 0002 Part 3)

This is better news than the original position, not merely a wash. Under the
original argument, the dominant source of disagreement for *any* metric was an
unknowable, unmeasured quantity — database drift of unstated magnitude. Under the
corrected picture, the dominant source of disagreement for the **compositional**
metrics is binomial sampling error from an unpublished but structurally ordinary
random draw — a process with a known distribution, simulable directly (ADR 0002
method (a), the subsampling floor) and predictable analytically (method (b)). The
two methods are no longer estimating a proxy for an unknowable drift term; they
are estimating the actual dominant term. This materially strengthens the
tolerance proposal that follows this ADR.

The **abundance** metric keeps the harder framing: its irreducible error still
includes real database drift with no known distribution, stacked on the same
unpublished-seed sampling error. Its tolerance will need to be wider and more
plainly a judgement call (ADR 0002 method (d)) rather than a derivation, and that
should be stated as such when proposed rather than dressed as more rigorous than
it is.
