# G1 Candidates: Which Published Result Do We Reproduce?

| | |
|---|---|
| **Status** | Decision pending. Awaiting principal's choice. |
| **Written** | 29 August 2026 |
| **Gate** | G1 (brief §5.5) — "Reproduce a published detection result on public data end to end, raw reads to reported finding." |
| **Scope** | Survey and recommendation only. No pipeline or detector code written. |
| **Verification standard** | Every accession, DOI, repo, file size and price below was confirmed against a live primary source on 29 August 2026. Anything unconfirmed is marked **NOT VERIFIED** and must not be relied on. |

---

## §0 Read this first: G1 as written is unpassable against CASPER data

This is the most important finding of the survey and it changes what the gate can mean.

SecureBio's own pipeline documentation (`docs/reproducibility.md` in `securebio/nao-mgs-workflow`) states verbatim:

> "even with identical parameters, it is not currently possible to fully reproduce a previous index if the current versions of some reference databases used in generating the index (e.g. Genbank, core_nt) have changed. As long as that remains true, the best way to ensure reproducibility is to use the exact same index directory as the one used in the original run."

And **there is no public production index.** The only indexes SecureBio publish are tiny test fixtures under `s3://nao-testing` (25.8 MB). The production index used for every published CASPER result is not distributed. Confirmed: the previously-documented public output bucket `s3://nao-mgs` now returns `NoSuchBucket`; `s3://nao-restricted` is requester-pays and returns 403 to anonymous callers; `data.securebio.org` redirects to a Google sign-in wall.

BLAST `core_nt` was last rebuilt 2026-08-19 and moves continuously. GenBank moves daily.

**Consequence.** Exact, number-for-number reproduction of any CASPER-derived published result is impossible for an outsider today. Not difficult — impossible, by a property of the target, not of our competence.

If we write G1's pass condition as "we got their number," we will fail a gate we could never have passed, and the brief instructs us to read that failure as *"the problem is operational competence with the stack."* We would draw a false conclusion about ourselves and spend weeks fixing a non-problem.

**Recommended amendment to the G1 pass condition** (for the principal to accept or reject):

> G1 passes when we independently regenerate a published per-sample quantity from raw public reads, using the authors' own pinned pipeline version and our own rebuilt index, and land within a pre-stated tolerance on a pre-stated number of samples — with the tolerance and sample count fixed **in writing before we look at any result.**

Two further points follow.

1. **Pre-register the tolerance.** Brief §8.4 names "optimising the benchmark instead of the problem" as a structural temptation. Choosing a tolerance after seeing the spread is exactly that failure in miniature. Fix it first.
2. **This is itself a publishable finding.** "Published wastewater metagenomics results are not exactly reproducible by third parties because production reference indexes are not distributed" is a real, citable methodological observation. It costs us nothing, it is honest, and per brief §5.4 and standing rule 6 it strengthens rather than weakens the Phase 0 preprint. Worth an ADR and a line in the paper.

---

## §1 How the candidates were assessed

Six independent verification passes were run against primary sources: NCBI eutils and BioProject, the ENA Portal API, the GitHub API, Crossref, Europe PMC, Unpaywall, Zenodo, figshare, AWS's machine-readable price feeds, and direct anonymous HTTP probes of the SRA Open Data S3 buckets.

Three ground rules were applied and are worth stating because they changed the answer:

- **A paywalled paper cannot anchor a gate.** If we cannot read the methods, we cannot know what we are reproducing.
- **A claim with no per-sample published value is not checkable.** A single aggregate number gives one comparison; a per-sample table gives as many independent comparisons as we care to run, at whatever subset size we can afford.
- **Cost was modelled from verified unit prices, not recalled ones.** The widely-cited Kraken2 throughput figure (~349M reads/CPU-hour, Wood et al. 2019) is **dangerously optimistic** — it used a 10.6 GB index. Against the 2026 Standard database (79.6 GiB on disk, **103.1 GiB RAM to load**) a 2026 benchmark gives ~0.8–1 Gbp/CPU-hour. That is a ~45× difference and it is the single biggest source of error in naive cost estimates.

### Unit costs used throughout (verified 29 Aug 2026)

| Item | Price | Note |
|---|---|---|
| SRA Open Data egress (`s3://sra-pub-run-odp`) | **€0.00** | Free to any region, incl. on-prem. Confirmed by anonymous S3 GET. |
| `sra-pub-src-3` … `-15` | requester-pays | Confirmed 403. Avoid. `src-1`/`-2` are free but a curated subset. |
| AWS `r7i.8xlarge` spot, eu-central-1 (32 vCPU / 256 GB) | $0.9908/h ≈ **€0.851/h** | **<5% interruption.** Best memory-heavy option. |
| AWS `c6i.8xlarge` spot, eu-west-1 (32 vCPU / 64 GB) | $0.7124/h ≈ **€0.612/h** | <5% interruption. |
| S3 Standard, eu-west-1 | $0.023/GB-mo ≈ **€0.0198/GB-mo** | |
| EBS gp3, eu-west-1 | $0.088/GB-mo ≈ **€0.0756/GB-mo** | 3.8× S3. Stage from S3; don't park data on gp3. |
| Kraken2, 2026 Standard DB | ~0.8–1 Gbp/CPU-h | Needs **128 GiB** instance. Memory-mapping instead of preloading costs up to **100×**. |
| Bowtie2 host depletion | ~1.1–1.4 Gbp/CPU-h | Scales with host fraction. |
| EUR/USD | 1.1643 | ECB reference, 2026-08-28. |

Two operational findings that shape every estimate:

- **Do not download to Madrid.** Measured throughput from this location to both ENA and SRA S3 was ~1.8–2.7 MB/s, i.e. **~6 GB/hour**. One CASPER run would take 10–14 hours; 1 TB would take a week. Data acquisition costs €0 but the local uplink is the binding constraint. All heavy pulls must happen inside the cloud.
- **`fasterq-dump` cannot subsample remotely.** NCBI's wiki states plainly there is no `-X`/`--maxSpotId` on `fasterq-dump`; it "processes always the whole accession." `fastq-dump` does have those flags, but **whether `-X N` actually reduces bytes transferred is NOT VERIFIED** and is the single highest-leverage unknown in this entire cost model. It is a ~30-minute experiment (run it in a container with a byte counter on the interface) and it should be the first thing we do.
- **SRA may hand us fabricated quality scores, and this specifically threatens the recommended metric.** NCBI's SRA Lite format replaces per-base qualities with a single constant — Q30 for reads passing the filter, Q3 for those rejected. Every FASTQ pulled from NCBI's `trace.ncbi.nlm.nih.gov` FASTQ endpoint during this survey came back with all-`?` (Q30) quality strings, and the SDL resolver returns a `.lite` object with `"noqual": true` when asked for `location=ncbi`. NCBI's own storage-model documentation states they intended to transition NCBI-side storage to SRA Lite entirely. **Always pull from `s3://sra-pub-run-odp`, which serves SRA Normalized with real qualities, and assert on the quality-string entropy of the first few thousand reads before processing anything.** This matters more here than it looks: Candidate 1's target metric is rRNA reads ÷ **QC-passing** reads, and QC passing is a quality-threshold decision. Fed constant Q30, every read passes, the denominator inflates, and the number is wrong in a way that looks entirely plausible.
- **Head-subsampling is provably biased, and worse than a first look suggests.** Illumina FASTQ records are emitted in flowcell block → surface → tile → y-coordinate order. Verified two ways: on a real CASPER run, the first 27,624 reads were *all* from lane 3, tile 1101, and the first 904,099 spanned five adjacent tiles on one surface; on two independent ENA runs, tile number decreased only 6 times in 200,755 reads and only 3 times in 773,961. `head -n` slices along exactly that axis. Measured bias on a whole file: **head-10,000 reads over-estimated mean Phred by +2.89 Q**, while a random 10,000 landed within 0.03 Q. Reads at the tile edge scored ~5.4 Q worse than tile centre, and since reads are y-sorted within tile, both `head` and `tail` land on the edge population. **Composition metrics do survive** — GC was 52.779% for head-10k against 52.790% for the whole file — **but anything quality-dependent does not.** True random subsampling requires streaming the whole 99–137 GB run, because ENA FASTQ is a single non-seekable gzip stream.

### Two pre-flight checks that are mandatory before any subsampling

Both were established empirically and either one silently invalidates a subsample.

1. **Check `AssemblyName` in `runinfo` first.** If it is non-empty, the SRA copy is an *aligned* archive (cSRA) and is sorted by reference position, not submission order. On a verified example (`SRR622461`, GRCh37) the first eight spots were pure telomeric repeat — the first N spots are literally the start of chromosome 1. Consecutive spots shared a mean of 70.8 twenty-mers; randomly chosen spots shared zero. No choice of N fixes this. If `AssemblyName` is set, head-sampling is not merely biased, it is meaningless.
2. **Check whether the run is multiple flowcells concatenated.** One ENA accession examined here was four separate MiSeq runs in one file, with per-block mean Phred ranging 31.70 to 35.09. `head -n 10000` sampled one of the four flowcells — 11.7% of the data, and by luck the best one. **This is a larger bias source than tile order** and CASPER runs at ~900M read pairs are very likely multi-lane. Parse the instrument/run/flowcell fields from the read headers and count distinct blocks before trusting any prefix.

---

## §2 The candidates

Five are surveyed in rank order, plus one warm-up and one item that belongs to a different gate.

---

### Candidate 1 — Justen et al., CASPER data descriptor *(RECOMMENDED)*

**Citation.** Justen L, Kaufman JT, Johnson MC, et al. "Deep untargeted wastewater metagenomic sequencing from sewersheds across the United States." medRxiv, DOI `10.64898/2026.03.05.26345726`. v1 posted 5 Mar 2026, **v2 posted 18 Mar 2026**. Open preprint, full text readable.

#### The specific claim, and why it is a fair test

The target is **per-sample taxonomic composition**: the rRNA fraction and Kraken2 category fractions for individual named samples, published for all 1,206 samples in the authors' repo.

Headline numbers (v2), each independently re-derived from the repo's own CSVs during this survey:

| Result | Published | Re-derived |
|---|---|---|
| Median sequencing depth | 986M read pairs (127M–3.25B) | 985,631,978 — exact |
| Median rRNA fraction | 61.1% (1.2–99.5%) | 61.09% — exact* |
| Vertebrate-virus reads, aggregate | 0.025% of total | 0.0246% — exact |
| Vertebrate-virus reads, per sample | median 0.01% (0.00–1.08%) | median 0.0102%, max 1.0815% — exact |
| Corpus | 1.2T read pairs / 357 Tb, 1,206 samples, 27 sites | sum = 1,230,515,723,173 pairs — exact |

*\*Only with the correct denominator. The repo's stored `rrna_fraction` column gives 60.02%; the paper's 61.1% is rRNA reads ÷ **QC-passing** reads. A reproducer using the obvious column silently misses. This trap is itself a good sign — it means the number is real and specific.*

This is a fair test of the stack because it exercises exactly the path everything downstream depends on: pull CASPER reads from SRA, run SecureBio's own production pipeline at its pinned version against a rebuilt index, and compare per-sample outputs to published per-sample values. If we cannot do this, we cannot do Workstream A at all. It is brief §5.5's "operational competence with the stack" in its purest available form.

Critically, **it is checkable at any scale we can afford.** Every one of the 1,206 samples has a published value, so 10 samples gives 10 independent comparisons. No other candidate has this property.

#### Data required

- **BioProject `PRJNA1247874`** (CASPER). Now holds **2,336 runs / 2,223 BioSamples / 491.9 Tbp** — note this has grown well past the paper's 1,206-sample snapshot. Filter to the repo's sample list or you will analyse a superset.
- Recommended subset: **10–20 samples**, chosen to span sites and depths.
- Per run: ~900M read pairs, ~78–100 GB compressed.
- The metric is computed on a **~1M read-pair subsample per lane**, not the full run — so at head-subsample tier, ~152 MB per sample.

Two data gaps to plan around:
- The repo's key column is named `sra_accession` but contains **BioSample IDs (SAMN…), not run accessions (SRR…)**. Zero `SRR` strings appear anywhere in the repo. SAMN→SRR mapping via the ENA filereport API is required first.
- **46 of the 1,206 samples have no public runs at all** (all Boston DITP, Jul–Dec 2025). Verified zero hits in both ENA and NCBI. This also quietly undercuts the paper's Boston clinical-correlation result.

**Free pre-flight check, zero compute:** the repo's `total_read_pairs` matches public SRA `read_count` exactly for **1,061 of 1,160 samples (91.5%)**. Validating our accession mapping against that costs nothing and catches errors before we spend anything.

#### Estimated cost and wall-clock

| Line | Estimate |
|---|---|
| SRA transfer | **€0** (Open Data bucket) |
| Index build (320+ GB of DB downloads, "several hours at least" per docs) | €10–17, ×3 for iteration → **€30–50** |
| Processing 12 samples at head-subsample tier | **€5–15** (dominated by DB load, not classification) |
| Validation: 1–2 samples via full streaming random subsample | **€5–15** |
| Storage (~600 GB S3, one month) | **€12–25** |
| **Total** | **€80–250** |

Wall-clock: **3–5 weeks.** The cost risk is low; the *time* risk is real and sits almost entirely in one place — see failure modes.

Every individual job here sits under the €100 approval threshold (brief §8.2). €100 ≈ 117 hours of `r7i.8xlarge` spot.

#### Tooling it forces us to learn that we need anyway

Essentially all of Workstream A, plus layers 1–2 of the §4.3 architecture:

- `securebio/nao-mgs-workflow` — the reference implementation for this whole problem, MIT, actively maintained (release 3.3.0.0 on 2026-08-26, 63 PRs merged since June)
- Nextflow ≥26.04.6, containerised execution, AWS Batch or single-instance EC2
- SRA acquisition at real scale, and the streaming/subsampling discipline that makes it affordable
- Kraken2 + Bracken against a pinned Standard DB, with the memory-preload discipline that avoids the 100× penalty
- SILVA rRNA depletion, human read removal, fastp QC
- Reference database pinning and hashing — brief §6.2's non-negotiable, learned against a live example

#### Odds it reproduces

**High for the gate as amended; zero for exact match.**

- Code published: **yes**, MIT, actively maintained.
- Methods complete: **unusually so.** Pipeline v3.0.1 index 20250825; Kraken2 `k2_standard_20250714`; SILVA v138.2 SSU+LSU NR99; BBDuk (BBTools v39.01) `k=27 minkmerfraction=0.4`; FASTP v0.23.4 with the exact parameter string; seqtk v1.5; Bowtie2 v2.5.4; Cutadapt v5.0; Nextflow v25.10.0. This is a better specification than most published bioinformatics.
- **~80%** we land per-sample composition metrics within a defensible tolerance.
- **~0%** we match read-for-read. The subsample seed is unpublished (`rseed=${randomSeed == "" ? "$RANDOM" : randomSeed}`) and the index is unreproducible per §0. Statistical agreement is the only available success criterion.

#### How it would fail, and how we would know

| Failure mode | Detection |
|---|---|
| **AWS Batch setup consumes the schedule.** Every non-local profile targets AWS Batch + Fusion + Seqera Wave. There is no Singularity/Apptainer/Conda path. This is the top wall-clock risk. | Timebox it. If Batch is not running in 3 days, fall back to the `ec2_local` profile on one large instance. An external CHTC/HTCondor fork exists (`dholab/nao-mgs-workflow-chtc`), confirming AWS coupling is the known portability barrier. |
| **Version pin is ambiguous.** The paper cites "v3.0.1" but the repo has **ten** tags `3.0.1.0`–`3.0.1.9` and no bare `3.0.1`. | Pick one, record the commit SHA in the run manifest, and note the ambiguity. Do not let it silently float. |
| **Head-subsample bias contaminates the metric.** Measured at +2.89 Q on mean Phred in a controlled test; larger still if the run is multi-flowcell. | Run the two mandatory pre-flight checks in §1 (`AssemblyName`, flowcell-block count), then validate on 1–2 samples with a true streaming random subsample. Composition metrics are expected to survive and quality-derived ones are not; confirm rather than assume. |
| **SRA Lite fabricated quality scores inflate the QC-passing denominator.** Constant Q30 means every read passes QC, and the resulting rRNA fraction is wrong but plausible-looking. | Pull only from `s3://sra-pub-run-odp`; assert on quality-string entropy in the first few thousand reads before processing. A uniform `?` column is the tell. |
| **Denominator mismatch on rRNA fraction.** | Pre-flight against the repo's own CSVs; 61.09% vs 60.02% is the tell. |
| **Kraken2 silently memory-maps instead of preloading.** nf-core's stock `process_high` requests 72 GB — **not enough** for the 2026 Standard DB at 103.1 GiB. | Wall-clock blowout of 10–100×. Budget 128 GiB instances and watch the first run's timing. |
| **Upstream DB drift breaks output outright.** Already happened in production: open issue #841 (2026-06-16), "Bracken output is empty due to Kraken2 standard database taxonomy change breaking domain-level classification." | Empty or nonsensical Bracken output. Check against the repo's published test fixtures first. |
| **Repo has no license.** `securebio/casper-paper` returns `"license": null` — all rights reserved by default. | Not a technical failure, but blocks redistribution of derived work. Resolve by email before publishing. (The pipeline repo itself *is* MIT.) |

---

### Candidate 2 — Poretsky et al., single measles infection *(RECOMMENDED as a scoped stretch goal, not as the gate)*

**Citation.** Poretsky RS, Dhiman VK, Hendricks DL, … Kaufman JT, O'Connor DH, Johnson MC. "Detection of a Single Measles Infection Using Untargeted Ultra-Deep Metagenomic Sequencing of Wastewater in Cook County, Illinois." *NEJM Evidence* 5(6), EVIDpha2600079. DOI `10.1056/EVIDpha2600079`. PMID 42060822. Published online 30 Apr 2026.

**Read this before anything else about it:** PubMed classifies the publication type as **Editorial**. It is an installment of "Public Health Alerts," a joint NEJM Evidence / CIDRAP short-format alert series — a brief field report, not a methods paper. It is **paywalled**, with no PMC deposit, no repository copy, and **no preprint version exists** (confirmed via Crossref). We cannot read its methods.

#### The specific claim

Verbatim from the abstract:

> "Out of more than 900 million reads sequenced from wastewater collected on September 14, 2025, 43 matched measles virus genotype B3."

Derived relative abundance ≈ **4.7 × 10⁻⁸**. The paper does not state this; it is our arithmetic.

This is the venture's actual operational regime — a handful of reads in a billion, in real wastewater, on CASPER data. That is exactly what makes it attractive and exactly what makes it dangerous as a gate.

#### Why it cannot be the primary gate

The reported finding is **not checkable as published**:

1. **The sample is not identified.** Four Chicago samples were collected on 2025-09-14, all public: `SRR35987638` (898.1M pairs), `SRR35987665` (905.5M), `SRR37428213` (866.2M), `SRR37428190` (828.0M). Only `SRR35987665` exceeds "more than 900 million," so it is *probably* the one — but that is inference, not a published fact.
2. **No detection criteria are published.** No aligner settings, no e-value or identity threshold, no minimum read length, no rule distinguishing 43 true hits from noise. At 4.7 × 10⁻⁸, **the threshold choice *is* the result.** Without it there is nothing to reproduce.
3. **No accession for the 43 reads**, no alignment file, no supplementary sequence data.
4. **No accession for the clinical isolate.** The central claim — that these reads link to one confirmed infection — is not independently checkable at all.
5. **No negative-control or false-positive analysis** is published.
6. **The sibling data descriptor does not cover it.** Justen et al. contains zero mentions of Cook County; its only measles content is Kauaʻi, Hawaii, and that data was **explicitly excluded from public release**.

If we get 38 reads, or 51, or 0, we cannot say whether we reproduced it.

#### The defensible reframing

Run it not as "reproduce 43" but as a **presence/absence and order-of-magnitude test with negative controls**:

> Do measles B3 reads appear at ~10⁻⁸ relative abundance in the Chicago samples of 2025-09-14, and are they absent from matched control samples at other dates and sites?

That is falsifiable, honest, and genuinely informative. The CASPER BioProject has 2,336 runs to draw controls from, and Chicago alone has 316 samples across CHI-A…CHI-D3. Either outcome teaches us something real.

#### Data, cost, and wall-clock

- 4 target samples: **301–400 GB**, ~1,092 Gbp total. Plus ~8 negative controls: roughly double.
- **This one cannot be subsampled.** Finding 43 reads in 905 million is the entire point; at 10% depth you expect 4.3 reads and Poisson noise destroys the signal. Full-depth processing is mandatory.
- Compute: ~2,100–2,500 CPU-hours for the 4 targets (Bowtie2 ~910 + Kraken2 ~1,213), i.e. 66–78 wall-hours on `r7i.8xlarge`. With controls and iteration: **€200–500.**
- Wall-clock: **2–4 weeks** on top of Candidate 1, and it shares Candidate 1's index build.

**This crosses the €100 single-job threshold (brief §8.2) and needs explicit approval, split into jobs of ≤€100.**

#### Odds

- **~60%** we detect measles B3 at the right order of magnitude in the right sample and not in controls.
- **~25%** risk we cannot confidently identify which of the four samples is "the" sample, muddying the result.
- **~0%** we land exactly 43.

#### Tooling

Same stack as Candidate 1, plus the thing Candidate 1 does not teach: **full-depth operation at real cost**. Learning what 900M read pairs actually costs in time and money, once, early, is worth the price on its own.

---

### Candidate 3 — Kantor et al., wastewater RNA virome / WVDB

**Citation.** Kantor RS, Shakya M, Ruth N, … Kaufman JT, … O'Connor DH, Johnson MC. "A genome-resolved view of the wastewater RNA virome." medRxiv, DOI `10.64898/2026.05.19.26353600`. v1 22 May 2026, v2 18 Jun 2026. CC-BY-NC-ND.

**Three corrections to how the brief cites this — see §3.**

#### The claim and target

Best reproducible target, from the paper's results:

> "Read mapping of individual samples to WVDB showed that the database accounted for an average of 18.3% (range 0.4 – 57.2%) of all clean, non-ribosomal RNA reads per sample."

The published WVDB is on Zenodo (`10.5281/zenodo.20276352`, CC-BY-4.0): `WVDB_v1.0.fasta` is only **98.1 MB**, so we skip database construction entirely — rebuilding it would mean reassembling ~500 Tbp across 321 samples, which is flatly infeasible.

The metric is a **ratio**, hence depth-invariant, which is what makes it cheap.

#### Data, cost, tooling

- **`PRJNA1247874` + `PRJNA1198001`** (both CASPER, both SecureBio-submitted). Paper used 321 samples, median 1.6B reads each.
- Suggested: 10–20 samples, head-subsampled to ~5M pairs (758 MB each).
- **€10–40**, wall-clock **1–2 weeks**.
- Tools are well pinned: fastp, bbduk v39.13, sra-human-scrubber v2.2.1, MEGAHIT v1.2.9, geNomad v1.11.0 (DB 1.9), CheckV v1.0.3 (DB 1.5), Kraken2 v2.17.1, vclust v1.3.1, Bowtie2 v2.5.4, BLASTn 2.16.0+.
- Teaches layers 1–3 including assembly and clustering, which Candidate 1 does not reach. Genuinely useful later.

#### Why it ranks third despite being cheap

**The verification target is a range, not a number.** The supplementary material is figures-only — no per-sample table of accessions, read counts or mapping percentages. Per-sample ground truth must be read off Figure 2B by eye.

"Did we land inside 0.4–57.2%?" is a 143-percentage-point window. Almost any non-broken pipeline passes it. That is not a gate; it is a formality. Matching the 18.3% *mean* requires processing enough samples to have a meaningful mean, which erodes the cost advantage.

- Code published: **partially.** `IL-wastewater/WVDB_workflows` (BSD-3-Clause) is the *database-building* pipeline only. The analysis and figure-generating scripts that produce the headline numbers are **not in the repo.**
- **~85%** we land inside the published range (nearly unfalsifiable); **~40%** we match the mean on a comparable sample set.

---

### Candidate 4 — Tisza et al., Texas wastewater virome

**Citation.** Tisza MJ, et al. "Sequencing-based detection of viruses in wastewater." *Nature Communications* 2023, DOI `10.1038/s41467-023-42064-1` (PMC10613200).

**This has the best provenance chain in the entire survey.** It is the only candidate where the full loop closes: raw reads ↔ paper-era code tag ↔ **paper-era database archived on Zenodo with a DOI** ↔ published intermediate table.

- Data: `PRJNA966185`, 2023-05 batch = **363 runs / 552.5 GB**. All 363/363 sample IDs in the Zenodo metadata join exactly to SRA `SampleName`/`LibraryName` — verified.
- Ground truth: Zenodo `10.5281/zenodo.7884454`.
- Code: `cmmr/EsViritu` (MIT, 54★, bioconda + biocontainers Docker, ReadTheDocs) + `cmmr/TX_wastewater_virome`.
- **Paper-era database still archived**: EsViritu DB v2.0.2 at Zenodo `10.5281/zenodo.7876309`, 133.3 MB, CC-BY-4.0, published 2023-04-28. This is the thing every other candidate lacks and it neutralises the §0 index-drift problem entirely.
- Cost: **€10–40** on a 20-run subset. Wall-clock 1–2 weeks. Odds: **~85%.**

**Why it ranks fourth despite that:** it is **hybrid-capture / targeted-capture**, not shotgun. Brief §7 is explicit — *"Our thesis requires untargeted data."* It is also not CASPER. It teaches EsViritu and good provenance hygiene, but it does not exercise the substrate or the regime the venture is built on.

`TX_wastewater_virome` carries **no license** (all rights reserved by default), though its `renv.lock` pins R 4.2.1 / Bioconductor 3.15.

---

### Candidate 5 — Karthikeyan et al., San Diego cryptic Omicron / Freyja

**Citation.** Karthikeyan S, et al. "Wastewater sequencing reveals early cryptic SARS-CoV-2 variant transmission." *Nature* 609:101–108 (2022). DOI `10.1038/s41586-022-05049-6`.

**Claim.** Omicron detected in Point Loma wastewater at ~1.7% abundance on **27 Nov 2021**, >10 days before the first San Diego clinical detection on 8 Dec.

- Data: `PRJNA819090` — a *growing* deposit, so filter by `collection_date ≤ 2022-02-28` to get the paper's 711 runs (5.55 GB). The 22 Point Loma samples are **709 MB**; the headline claim reduces to **one 36 MB file, `SRR18541076`**.
- Code: `andersen-lab/Freyja` (BSD-2, commits daily, bioconda). Avoid the paper's Docker image — `andersenlabapps/freyja` was last updated 2021-11-24. Avoid `C-VIEW` — hard-wired to AWS with literal subnet IDs.
- **It has been independently reproduced.** Gangwar et al. (PLOS Comput Biol 2026) reanalysed the same 22 samples and published side-by-side Freyja / WEPP / clinical per-sample abundances in a free supplementary `.xlsx`. **A ready-made numerical diff target that no other candidate offers.**
- Cost: **under €20.** Wall-clock **2–4 days.**
- Odds: **~90%** we detect Omicron on 2021-11-27. **~15%** we land 1.7% without intervention; **~70%** with `freyja barcode-build --pb` against the date-matched UCSC MAT `public-2021-11-27.all.masked.pb.gz`.

**Known failure mode, and it is the interesting part.** Freyja's barcode archive begins **2023-03-01** — there is no 2021 or 2022 barcode. Today's basis set has 3,993 lineages against ~1,500 in 2021, so the deconvolution differs. Every lineage the claim needs still exists (B.1.1.529, BA.1, B.1.617.2, 244 `AY.*`, B.1.621, B.1.1.7), so detection will reproduce and **the exact 1.7% will not.**

That discrepancy is a near-perfect teaching case for brief §6.2 — *"Database drift silently changes results"* — encountered for €20 instead of €500.

**Why it ranks fifth:** reference-based SARS-CoV-2 variant deconvolution is not pathogen-agnostic detection. It teaches SRA fetch, primer trimming, alignment and a published-number diff, but nothing about layers 3–5. Not CASPER.

---

### Warm-up (not a candidate) — Canada VDPV2 poliovirus, ~€5

**Citation.** "Sporadic detection of vaccine-derived poliovirus type 2 in Canadian wastewater in August 2022." *Scientific Reports* 2025, DOI `10.1038/s41598-025-92912-x`.

The cleanest, cheapest end-to-end loop found anywhere in this survey:

- `PRJNA1186727` — **4 runs, 1.6 GB** (3× GridION VP1 amplicon + 1× iSeq).
- Ground truth: GenBank **PQ641085–PQ641090**, all six verified live, with names mapping 1:1 onto the runs.
- Code: **PIRANHA v1.0.6** — the exact tag the paper names exists, GPL-3.0, with a **Dockerfile, `main.nf` Nextflow workflow, `nextflow_schema.json`**, bioconda, Docker Hub, and an 8.7 MB demo.
- Reproduction: 3 nanopore runs → piranha → 903 bp VP1 consensus → diff against PQ641088/89/90. **Under an hour, effectively free.**

This is not a G1 candidate — it is targeted amplicon nanopore sequencing, which the thesis explicitly excludes, and it teaches almost nothing about metagenomics. But as a **day-zero smoke test** it proves the Nextflow + Docker + SRA + published-reference-diff loop works before we spend a euro on anything larger. Recommended regardless of which primary candidate is chosen.

*(Caveat: the paper also used CLC Genomics Workbench v24.0.1, proprietary, for some steps. The nanopore consensus path reproduces cleanly; the Illumina complete-genome path will not.)*

---

### Belongs to G2, not G1 — Grimm et al., P2RA sensitivity model

**Citation.** Grimm SL, Kaufman JT, Rice DP, Whittaker C, Bradshaw WJ, McLaren MR. "Inferring the sensitivity of wastewater metagenomic sequencing for early detection of viruses: a statistical modelling study." *The Lancet Microbe* 6(11):101187, Oct 2025. DOI `10.1016/j.lanmic.2025.101187`. **CC BY 4.0, open access.**

This is the brief's §5.2 calibration anchor — the RA(1%) values that Workstream B must match. It is nearly free to reproduce (**684 MB from figshare `10.6084/m9.figshare.28395104.v1`, no raw reads at all**), and the published ground truth is committed in the repo as `tables/table_s5.tsv`. Validating the entire modelling layer without touching a single read is excellent value.

**But it does not satisfy G1 as written.** It starts from processed pipeline outputs, not raw reads. G1 says "raw reads to reported finding."

Do it anyway, as a separate ~€0–10 / 2–5 day task, because it de-risks G2. Known gotchas: `naobservatory/p2ra-manuscript` is **archived read-only since 2026-01-12** with **no license**; `mgs.py` hardcodes a `bioprojects/` directory that does not exist in the repo; the figshare payload is 35 files with only 7 distinct filenames repeated and no path prefixes; dependencies are barely pinned (`pystan~=3.6`, `pydantic~=1.10` which is EOL, and unpinned numpy/pandas/scipy); a `pystan` build failure on Apple Silicon is documented. Their own issue #23, *"Ensure full reproducibility,"* is still open and now frozen by the archiving.

---

## §3 Corrections to the operating brief

Per standing rule 4 (brief §0.2) and CLAUDE.md's "When this file or the brief is wrong," these are proposed as amendments, not applied unilaterally. None touch §2.

**3.1 — §4 over-reads Kantor et al. This is the substantive one.**

The brief's §4 epigraph cites Kantor et al. for two claims: that read-based methods cannot separate novel from previously-seen unclassified sequences, and that novel pathogens do not assemble well at relevant abundances.

Both trace to **a single sentence in that paper's Abstract**, offered as motivating framing, not as a result:

> "This presents a challenge because genomes may not assemble well for novel pathogens of interest, but read-based methods cannot currently separate novel from previously seen unclassified sequences."

Three problems:

- **The paper is a partial *solution* to the first claim, not evidence it is open.** Its stated purpose is to "enable the detection of novel viral sequences by removing previously unclassified reads from consideration as novel threats," and it delivers: on average 56% of reads were unclassified by Kraken2, and **10.9% of those mapped to WVDB** — i.e. a measurable slice of "unclassified" was in fact previously seen. Citing it as proof the problem is unsolved inverts its contribution.
- **The second claim is hedged in the original** ("*may* not assemble well") and its supporting observation is about **known** viruses: "Human respiratory viruses detected previously by read-based methods were generally too low in abundance for whole-genome assembly." The extension to *novel* pathogens is the citing author's inference.
- **There is no spike-in, subsampling or limit-of-detection experiment anywhere in the paper.** Support for both claims is observational.

The brief's own margin note anticipated this: *"Verify current status: this is exactly the kind of claim that becomes false when someone solves it."* It is now partially solved.

**This does not damage the thesis — it sharpens it.** §4.2 already argues that novelty alone is not the signal and that correlated cross-site growth is. Kantor et al. supports that: subtracting the previously-seen fraction makes the remaining novel fraction cleaner, which is upstream of layer 4, not competitive with it. Recommend rewriting §4's epigraph to cite the paper for what it demonstrates, and noting that a load-bearing empirical claim about novel-pathogen assembly limits **does not yet exist in the literature and would have to be ours** — which is an argument for the harness, not against it.

**3.2 — Appendix A metadata.** Kantor et al. is v1 22 May / v2 18 Jun 2026 (brief says "June 2026" — v2 only). DOI `10.64898/2026.05.19.26353600`; **note medRxiv's 2026 prefix is `10.64898`, not `10.1101`.** Rose Kantor is now at **Lawrence Livermore National Laboratory**, not UC Berkeley. It has a **SecureBio co-author (Jeff Kaufman)** and analyses CASPER data, so it cannot serve as independent corroboration of CASPER results.

**3.3 — The measles paper's status.** Appendix A lists it as a source without qualification. It is an **editorial-format "Public Health Alerts" item**, paywalled, with no preprint and no PMC copy. It cannot bear methodological weight. Recommend annotating it as such.

**3.4 — §3.1 read-pair figure needs reconciliation.** The brief states "roughly 2.9 trillion read pairs uploaded to NCBI SRA." `PRJNA1247874` currently reports **1.63 trillion read pairs / 491.9 Tbp across 2,336 runs**; Justen et al.'s 1,206-sample subset is 1.2T pairs / 357 Tb. The 2.9T figure is not contradicted — it may span multiple BioProjects or be forward-looking — but its basis should be pinned down before it is used in any comparison.

**3.5 — §3.1 BioProject description.** `PRJNA1379685` is described as the "Boston nasal swab programme." Its NCBI title is *"Metagenomic sequencing data from pooled respiratory samples (Zephyr)"*, human nasopharyngeal metagenome, **Oxford Nanopore** (MinION/PromethION), 448 runs. Note **442 of 448 runs report zero bases in ENA** — treat its size metadata as provisional.

**3.6 — §6.1 "Nextflow, nf-core conventions" needs a caveat.** `nao-mgs-workflow` borrows nf-core's *layout* but is **not nf-core conventioned**: `nextflow_schema.json` returns 404, and its profiles are `standard, batch, ec2_local, ec2_s3, test_run, nf_test, rust_dev` — no `test`/`docker`/`singularity`/`conda`. Every non-local profile targets **AWS Batch + Fusion + Seqera Wave**, and it requires Nextflow ≥26.04.6. If we adopt their pipeline we inherit AWS coupling, which sits directly against the Phase 1 deployment model in §6.1 ("a national lab can run a Nextflow pipeline on its own cluster without our help"). **Recommend an ADR before adopting.** An HPC fork exists (`dholab/nao-mgs-workflow-chtc`, adding HTCondor support), confirming this is a real and known barrier.

**3.7 — §5.5 G1 pass condition.** See §0. Recommend amending to a pre-registered statistical tolerance.

---

## §4 Ranked recommendation

**Run Candidate 1 as G1, with Candidate 2 as a scoped stretch goal, preceded by the €5 polio warm-up.**

Concretely, in order:

| Step | What | Cost | Time |
|---|---|---|---|
| 0 | **Measure `fastq-dump -X` byte transfer** in a throwaway container; on the same run assert real quality scores (not SRA Lite) and check `AssemblyName` is empty | €0 | 1 hour |
| 1 | **Polio VDPV2 warm-up** — piranha v1.0.6 → VP1 consensus → diff vs PQ641088/89/90 | <€5 | 1–2 days |
| 2 | **Pre-flight**: SAMN→SRR mapping; `total_read_pairs` vs SRA `read_count`; per-run `AssemblyName` and flowcell-block count across the chosen samples | €0 | 1 day |
| 3 | **Pre-register** tolerance, sample count and sample selection, in writing | €0 | — |
| 4 | **G1 primary**: Candidate 1 on 10–20 CASPER samples | €80–250 | 3–5 weeks |
| 5 | **G1 stretch** (separate approval): Candidate 2, reframed with negative controls | €200–500 | 2–4 weeks |
| | **Total** | **€285–755** | **6–10 weeks** |

That fits inside the 3,000–5,000 EUR Phase 0 envelope with substantial room, and inside the month-3 gate if started now.

### Reasoning

**Why Candidate 1 wins.** It is the only candidate that is simultaneously on the right substrate (CASPER, per your stated preference and brief §5.1), on the right modality (untargeted shotgun, which the thesis requires), against a complete published method specification, and — decisively — **checkable per sample at whatever subset size we can afford.** Every other CASPER candidate fails one of those. The measles alert has no readable methods; Kantor's target is a 143-point range. Candidate 1's published per-sample table converts an unaffordable reproduction into an affordable one without weakening the test, and its free pre-flight check catches accession errors before we spend anything.

**Why the measles result is a stretch goal rather than the gate.** It is the most *interesting* candidate and the closest to the venture's real operating regime, which is exactly why it is tempting and exactly why it is a trap. A gate whose target quantity is unpublished, whose sample is unidentified, whose detection threshold is unstated, and whose linking evidence has no accession is a gate that cannot be failed honestly — and per brief §5.5 a G1 failure is supposed to mean something specific about our competence. Scoped as presence/absence with negative controls it becomes a genuine, falsifiable, valuable experiment. It should just not be the thing the gate hinges on.

**Why not Candidate 4, despite the best provenance.** Tisza et al. is the most reproducible thing in this survey and its Zenodo-archived paper-era database dissolves the §0 problem completely. If G1 were only about proving we can reproduce *something*, it would win. But it is hybrid-capture rather than shotgun — and brief §7 states plainly that the thesis requires untargeted data — and it is not CASPER. It would be a clean pass that teaches us less about the system we are actually going to build. Worth keeping in reserve: **if Candidate 1 fails for reasons that turn out to be about SecureBio's infrastructure rather than our competence, Candidate 4 is the control experiment that distinguishes the two.** That is a genuinely useful thing to have on the shelf.

**Why the warm-up is not optional.** Step 1 costs €5 and a day, and it independently de-risks the four things every later step depends on: Nextflow runs, containers pull, SRA fetch works, and a published reference diff is achievable. Discovering any of those is broken while also debugging a 320 GB index build would be miserable and slow.

### One strategic finding outside the gate

Academic compute is essentially closed to a pre-formation solo project. EuroHPC requires an employment contract valid 3+ months past the allocation; de.NBI requires verification by a German university PI; EOSC grants zero credits without an eduGAIN `employee`/`staff`/`faculty` assertion; AWS/Google/Azure research credits all require an accredited institution. The exceptions are `usegalaxy.eu` (free registration, no affiliation clause, Kraken2 2.17.1 + Bracken 3.1 confirmed live, 250 GB storage) and CZ ID.

**A single unpaid visiting-researcher affiliation at a Spanish university with eduGAIN flips roughly nine of those rows at once.** That bears on §11.1: an academic affiliation has compute and credibility value *independent of* the co-founder search, and might be worth pursuing on a separate track and a faster timeline. Flagging, not recommending — this is a §11 question for you.

---

## §5 What I need from you

1. **Which candidate?** My recommendation is 1 + 2, with the warm-up.
2. **Do you accept the §0 amendment to G1's pass condition?** If not, G1 as literally written cannot be passed against CASPER data and we should choose Candidate 4 instead, which can.
3. **Pre-registered tolerance and sample count** — I will propose specific numbers once you pick, and they must be fixed before any result is looked at.
4. **Approval posture for Candidate 2**, which exceeds €100 and must be split into jobs of ≤€100.
5. **Do you want the §3 brief corrections applied** as a v1.1 patch with a changelog entry?

Nothing has been started. Awaiting your choice.

---

## Appendix: source register

Every item verified against a live primary source on 29 August 2026.

| Fact | Source |
|---|---|
| Measles alert: DOI `10.1056/EVIDpha2600079`, PMID 42060822, editorial type, paywalled, no preprint | Crossref; PubMed efetch XML; Unpaywall; PMC search |
| Four Chicago runs of 2025-09-14 and their spot counts | NCBI efetch / BioSample |
| Kantor et al.: DOI `10.64898/2026.05.19.26353600`, v1/v2 dates, verbatim abstract and results quotes, tool versions | medRxiv full text |
| WVDB on Zenodo `10.5281/zenodo.20276352`, file sizes | Zenodo API |
| Justen et al.: DOI `10.64898/2026.03.05.26345726`, all headline numbers, v1↔v2 divergence, Hawaii exclusion wording | medRxiv v1 + v2 full text; supplementary PDF |
| `securebio/casper-paper` contents, 14 commits, last 2026-03-31, `license: null`; SAMN-not-SRR column; 46 samples with no public runs | GitHub API; repo clone; ENA + NCBI cross-check |
| `securebio/nao-mgs-workflow`: MIT, release 3.3.0.0 (2026-08-26), ten `3.0.1.x` tags, no `nextflow_schema.json`, AWS-only profiles, issue #841 | GitHub API |
| `docs/reproducibility.md` verbatim index-irreproducibility statement | repo file |
| No public production index; `s3://nao-mgs` returns `NoSuchBucket`; `data.securebio.org` behind Google sign-in | direct S3 + HTTP probes |
| `PRJNA1247874`: 2,336 runs / 491.9 Tbp. `PRJNA1379685`: Zephyr, ONT, 448 runs, 442 with zero bases | ENA Portal API; NCBI esummary |
| Grimm et al. Lancet Microbe DOI `10.1016/j.lanmic.2025.101187`, CC BY 4.0; `p2ra-manuscript` archived 2026-01-12, no license, open issue #23; figshare `10.6084/m9.figshare.28395104.v1` | Crossref; Europe PMC; GitHub API; figshare API |
| Karthikeyan Nature DOI `10.1038/s41586-022-05049-6`; `PRJNA819090` 711-run 2022 subset = 5.55 GB; 22 Point Loma = 709 MB; `SRR18541076` = 36 MB | ENA Portal API |
| Freyja BSD-2, daily commits; barcode archive begins 2023-03-01; UCSC MAT `public-2021-11-27` exists | GitHub API; UCSC hgdownload |
| Gangwar et al. PLOS Comput Biol `10.1371/journal.pcbi.1014124`, free S4 table with per-sample Freyja/WEPP/clinical values | publisher page (HTTP 200) |
| Tisza et al. `10.1038/s41467-023-42064-1`; Zenodo `10.5281/zenodo.7884454`; EsViritu DB v2.0.2 at Zenodo `10.5281/zenodo.7876309`; 363/363 sample-ID join | Zenodo API; SRA metadata |
| Polio: Sci Rep `10.1038/s41598-025-92912-x`; `PRJNA1186727` 4 runs / 1.6 GB; GenBank PQ641085–PQ641090; piranha v1.0.6 tag with Dockerfile + `main.nf` | NCBI esummary; GitHub API |
| SRA ODP buckets free / `src-3`–`-15` requester-pays; `fasterq-dump` has no `-X`; ENA FASTQ is single non-seekable gzip; CASPER tile bias | anonymous S3 GET; NCBI sra-tools wiki + source; direct decompression of `SRR37092467` |
| Illumina FASTQ record order (flowcell → surface → tile → y); header field definitions; tile numbering `[Surface][Swath][Tile]` | Illumina BaseSpace FASTQ docs; bcl2fastq2 v2.20 guide (#15051736 v03); Illumina Knowledge #3082; header parse of `ERR2931070`, `ERR1605464` (tile decreased 6 and 3 times respectively) |
| Head-sampling bias +2.89 Q vs random; GC immune (52.779% vs 52.790%); tile-edge gradient ~5.4 Q; one accession = 4 concatenated flowcells | direct measurement on `ERR1605464`, `ERR2931070` |
| Flowcell position affects quality | FastQC "Per Tile Sequence Quality" module docs; BBTools `FilterByTileGuide.txt`; Illumina NovaSeq lane-edge note M-AMR-00104 v1.0; Dolan & Denver, *BMC Bioinformatics* 2008;9:250 |
| Aligned (cSRA) archives are reference-position sorted; `AssemblyName` flags them | `SRR622461` — first 8 spots pure telomeric repeat; consecutive spots share 70.8 twenty-mers vs 0.00 for random pairs. **n=1 run; no NCBI doc states the rule** |
| SRA Lite constant quality scores (Q30 pass / Q3 reject); `.sralite` extension; planned NCBI-side transition | NCBI SRA data-formats and data-storage-model docs; observed all-`?` quality strings from the trace FASTQ endpoint; SDL `"noqual": true` |
| All AWS prices | AWS machine-readable price feeds, published 2026-07-20 to 2026-08-29 |
| Kraken2 2026 Standard: 79.6 GiB disk / 103.1 GiB RAM; ~0.8–1 Gbp/CPU-h | `benlangmead.github.io/aws-indexes/k2` (byte-checked); Lazzaro et al., *Front. HPC*, `10.3389/fhpcp.2026.1860848` |
| EuroHPC / de.NBI / EOSC / AWS-research eligibility clauses | respective official call and programme documents |

**Known gaps.**

- The measles alert's own methods, data-availability and code-availability statements were never read — `evidence.nejm.org` returns 403 and no open copy exists anywhere. Everything stated about its internal methods is inference from sibling publications and is marked as such.
- Whether `fastq-dump -X N` proportionally reduces bytes transferred is **NOT VERIFIED** and is step 0 of the plan above.
- No Illumina document explicitly states FASTQ record *emission order*. The ordering above is structural inference from the documented CBCL tile-block layout, plus direct measurement on three runs. It held on every run examined, but it is not a vendor guarantee.
- The cSRA reference-position ordering was confirmed on **one** run. No NCBI document states the rule, so treat `AssemblyName` as a warning flag rather than a proven law.
- The *direction* of head-sampling bias is not predictable. On both runs measured, surface 1 (written first) was better than surface 2, so `head` over-estimated quality — but a run with a defect on an early tile would flip the sign. Assume bias, not a known sign.
- Community forums (biostars, SEQanswers) were unreachable from this environment and nothing from them is cited.
