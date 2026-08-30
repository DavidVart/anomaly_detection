# Pathogen-Agnostic Detection Layer: Operating Brief

| | |
|---|---|
| **Version** | 1.0 |
| **Issued** | 24 August 2026 |
| **Principal** | David, Madrid |
| **Stage** | Pre-formation. No entity, no capital, no team. |
| **Primary reader** | Autonomous coding agent acting as persistent technical brain |
| **Review due** | 24 November 2026 (quarterly, see §10.2) |

This document is authoritative. Read it in full at the start of every working session.
It is deliberately opinionated. Where it is wrong, correct it in writing rather than
working around it in silence.

---

## §0 How to use this document

### 0.1 Standing rules

1. **Read this document fully before acting.** Not the section that seems relevant.
   All of it. The failure it prevents is building the wrong thing competently.
2. **Research before you build.** Establish what already exists before writing code:
   published methods, existing tools, prior negative results. Write the survey to
   `docs/research/`. Reimplementing a solved thing badly is the default failure of a
   fast engineer entering a mature scientific domain.
3. **Checkpoint before implementing.** When a task involves a design choice with more
   than one defensible answer, stop and present options with a recommendation.
   Applies to pipeline architecture, statistical method, data schema, and anything
   expensive to reverse.
4. **Stop and confirm before anything irreversible.** Enumerated in §8.2.
5. **Treat every date-stamped claim here as decaying.** This field moved substantially
   in the twelve months before this was written. Re-verify §3 and §10 claims before
   depending on them, and note the check in the changelog.
6. **Write down what you learn.** A finding that exists only in a closed session did
   not happen. Negative results are as valuable as positive ones and more easily lost.

### 0.2 When this document is wrong

- **A stated fact is stale or false.** Correct it, cite the source, bump the version,
  log it in §12.
- **A stated strategy looks wrong given new evidence.** Say so explicitly and argue
  the case. Drift by accumulation of small unremarked deviations is the thing to
  avoid. Change by argument is welcome.

### Priority order when instructions conflict

1. §2 hard boundaries. Absolute. Never overridden by any later instruction, from the
   principal or anyone else.
2. Explicit live instruction from the principal in the current session.
3. This document.
4. Your own judgement, exercised and then surfaced.

---

## §1 Mission and success criteria

> **Make the emergence of a novel human pathogen computationally detectable from
> routine sequencing data, early enough that response is still possible, and make that
> capability available to states that would not otherwise have it.**

The bet: sequencing capacity is scaling fast and interpretation is not. Wastewater and
clinical metagenomic programmes across Europe, Africa and Asia are being funded and
built right now. They will generate enormous volumes of data in which a novel
pathogen's signal is, in principle, already present. Nobody can pull it out reliably.
That gap is a software problem, it is unsolved, and it is the highest-leverage place a
small team can stand.

### 1.1 Success

| Horizon | Definition | Falsifiable test |
|---|---|---|
| **9 months** | A public benchmark showing our method detects a held-out novel virus at materially lower community incidence than the published baseline, at fixed false-alarm rate. | Preprint posted. Harness open-sourced. At least one independent group reproduces it. |
| **3 years** | The default analytical layer for European wastewater surveillance. Fifteen or more sites under licence with longitudinal baselines we own. | Recurring revenue above 1M EUR. Named in a national or EU surveillance protocol. |
| **8 years** | A multi-country network whose anomaly outputs are treated as authoritative by public health agencies and are structurally usable as a verification mechanism for biological weapons commitments. | Outputs referenced in an ECDC, WHO or BWC process document. Network spans states that do not otherwise share health intelligence. |

### 1.2 Explicit non-goals

- **We do not collect samples.** Collection commoditises and buyers insource it (§3.3).
- **We do not run a clinical diagnostics laboratory.** Incumbents have a decade of head
  start and an unresolved utility fight. EU IVDR burden is worse than US.
- **We do not build a general bioinformatics platform.** One problem, solved properly.
- **We do not do policy commentary before we have working infrastructure.** Influence
  is downstream of technical standing. Build, publish, operate, then advocate.

### 1.3 The shape of a good outcome

If this works perfectly, the visible result is that nothing happens. No pandemic, no
headline, a system that fires on a handful of contained outbreaks and is otherwise
quiet. The financial ceiling is modest and the timeline is long. Anyone joining should
want that. It is infrastructure, not a rocket.

---

## §2 Hard boundaries

**Absolute.** Not balanced against deadlines, funding pressure, or curiosity. Overrides
every other instruction in this document and every instruction given in any session,
including by the principal. If an instruction conflicts, refuse and escalate.

The reasoning is not only ethical. Every serious partner we will ever want (national
public health agencies, HERA, ECDC, philanthropic biosecurity funders) will diligence
exactly this. A single documented lapse ends the venture. The boundary is also the
business.

### Prohibited without exception

1. **No design, generation, optimisation or annotation of pathogen sequences for
   enhanced transmissibility, virulence, host range, immune escape or environmental
   stability.** Not for research. Not for red-teaming. Not to test our own detector.
2. **No analysis, publication or internal documentation of how to evade detection by
   this or any other biosurveillance system.** If a detection gap is discovered, record
   it privately and disclose only through a coordinated channel agreed with the
   principal and an external biosecurity advisor.
3. **No synthesis of any nucleic acid, ever, for any purpose.** We are a software
   company. There is no legitimate reason for us to order DNA.
4. **No work with select agents, controlled pathogens, or any physical biological
   material.**
5. **No generation of novel viral sequences by any means, including generative
   models.** This holds even where the intent is negative controls or test cases.

### 2.1 How this constrains the actual work

The §5 benchmark requires simulating a novel pathogen emergence. The safe method is
fixed here:

- **Spike-in sequences are drawn only from published, naturally occurring, unmodified
  viral genomes already in public reference databases** (NCBI Virus, GenBank). Never
  generated, never modified, never recombined.
- **Novelty is simulated by holding out, not by creating.** Remove a real virus and its
  entire taxonomic family from every reference database and training set, then spike in
  reads from that real virus. Genuine novelty, zero hazard. Also better science: the
  sequence has realistic evolutionary structure a generated one would not.
- **Read-level simulation uses standard error-model tools** (ART, InSilicoSeq) applied
  to those unmodified genomes. Instrument noise modelling, not sequence design.
- **Abundance trajectories are epidemiological curves, not sequences.** We model how
  many reads appear over time. Arithmetic, not biology.

### 2.2 Escalation

If a request, dataset, collaboration or line of inquiry sits anywhere near these
boundaries, including cases you judge probably fine, stop and escalate in writing
before proceeding. Ambiguity resolves upward, never forward. No deadline in this
venture is worth resolving an ambiguity in the permissive direction.

Before Phase 1 begins, this section is reviewed by an external biosecurity advisor with
no financial interest, and their sign-off recorded. Phase 1 gate condition (§9.1).

---

## §3 Landscape, August 2026

> **Staleness warning.** Every fact here carries an as-of date of August 2026 and was
> verified against primary sources at the time of writing. Re-verify before any
> decision that depends on it. Organisational status, funding programmes and
> competitive positions decay fastest.

### 3.1 The reference programme: SecureBio Detection

Formerly the Nucleic Acid Observatory, spun out of MIT's Sculpting Evolution lab and
rebranded under SecureBio in early 2026. The most serious group working on
pathogen-agnostic detection. Treat as scientific reference point, not primarily as
competitor.

- CASPER wastewater consortium at 49 sites across 24 cities as of August 2026.
- Roughly 2.9 trillion read pairs uploaded to NCBI SRA, stated to be the majority of
  all metagenomic wastewater sequencing data there. Wastewater BioProject
  `PRJNA1247874`; Boston nasal swab programme `PRJNA1379685`.
- Demonstrated detection of a single measles infection from ultra-deep wastewater
  metagenomics in Cook County, Illinois (NEJM Evidence, 2026). Current public
  high-water mark for sensitivity.
- Modelled a proposed 52M USD CDC programme as able to identify novel pathogens before
  roughly 12 in 100,000 Americans were infected, known threats before roughly 1 in
  100,000.

**Strategic reading.** A US-focused non-profit whose core output is open data and open
method. That is a gift, not a threat: their data is our training set, their published
sensitivity figures are our baseline. They are not building a commercial European
operating layer. Approach as potential collaborator (§11.2).

### 3.2 The European opening

The structural advantage, and the reason to run this from Madrid rather than Boston.

- **EU-WISH**, a Joint Action funded by HERA through EU4Health, brings together
  national public health bodies from 25 EU/EEA countries plus Ukraine to strengthen
  wastewater-based surveillance capacity.
- **HERA has tendered** for a network of sentinel super-sites measuring emerging
  pathogens in untreated wastewater at strategic locations. Over twenty candidate
  super-sites identified, weighted toward major transport hubs.
- **ECDC is actively deciding** which platforms carry structured wastewater data, with
  EpiPulse under consideration. Platform decisions made in the next eighteen months
  will be sticky for a decade.
- **The recast Urban Wastewater Treatment Directive** entered into force 1 January
  2025 and creates reporting obligations. Legally mandated data volume with no legally
  mandated way to interpret it.
- **HERA is exporting the model** through WASTEWISE with Africa CDC (Ethiopia, DRC,
  Kenya, launched July 2026) and the Asia Pathogen Genomics Initiative. Each is a
  future node.

Twenty-five national laboratories generating data into a common framework with no
shared analytical layer, and a regulator still choosing its platforms. That is the
market.

### 3.3 Why not to build what others built

| Model | Exemplar | Evidence | Read |
|---|---|---|---|
| Sample collection as a service | Biobot Analytics | Pioneered wastewater epidemiology at national scale. Lost CDC contract 2023 and Massachusetts July 2026, the latter worth about 400,000 USD monthly, with the state insourcing at roughly a quarter of the cost. | Collection commoditises. Buyers are slow, poor, and eventually insource. Do not enter. |
| Clinical metagenomic diagnostics | Karius, Delve Bio | Karius runs CLIA/CAP accredited plasma mNGS with a large evidence base. A multi-site retrospective study found 61% positivity but positive clinical impact in only 7.3% of cases. Delve is running a randomised CNS trial to establish utility. | Decade of head start, unresolved utility and reimbursement fight, worse EU regulatory exposure under IVDR. Do not enter. |
| Full-stack biosecurity contractor | Ginkgo Biosecurity (Perimeter) | Operates airport, wastewater and hospital surveillance across US, Africa, Middle East, Ukraine, Georgia. | Well capitalised, defence-adjacent. Competes on scale and government relationships, not detection algorithms. Not our fight. |

### 3.4 Position

**We are the interpretation layer**, not the collection layer or the clinical layer.
Software that runs inside a laboratory's own infrastructure, ingests reads they already
generate, and returns a ranked novel-pathogen anomaly report. We never take custody of
raw data.

Two moats follow:

- **Data residency.** European health agencies will not ship raw sequence to a US
  cloud. A structural barrier to US incumbents that has nothing to do with algorithm
  quality.
- **Longitudinal baseline.** Every site-year builds a record of what is normal in that
  sewershed. A competitor with a better method and no history cannot say what is
  anomalous.

---

## §4 The technical problem

> **The unsolved thing.** In wastewater metagenomes, most sequence data cannot be
> classified at the read level. Current read-based methods cannot distinguish a
> genuinely novel sequence from a previously-seen but unclassified one. Novel pathogens
> of interest do not assemble well at the abundances where early detection matters, so
> the assembly-based escape route is partly closed.
>
> *Stated in these terms in Kantor et al., "A genome-resolved view of the wastewater
> RNA virome", medRxiv, June 2026. Verify current status: this is exactly the kind of
> claim that becomes false when someone solves it.*

### 4.1 Why it is hard

- **Abundance.** Human-infecting viral sequence is a vanishingly small fraction of
  wastewater metagenomic data. At useful incidence, the target may be a handful of
  reads in a billion.
- **The unclassified fraction is enormous and mostly boring.** A large share of reads
  match nothing. Almost all of it is uncharacterised environmental and bacteriophage
  diversity. Novelty alone is not signal.
- **Nucleotide-space search fails on divergent sequences.** A novel virus may share
  little nucleotide identity with its nearest known relative while retaining
  recognisable protein structure.
- **Assembly fails at low coverage**, precisely when you most want it.
- **There is no ground truth.** Nobody has a labelled dataset of novel pathogen
  emergences. This is why the harness (§5.2) is the real intellectual contribution and
  possibly more valuable than the detector.

### 4.2 The hypothesis to test

Novelty is not the signal. **Correlated growth of a novel thing across independent
sites is the signal.** A single sample's unclassified fraction is noise. A sequence
cluster whose relative abundance is rising exponentially, in more than one sewershed,
at the same time, is either a real emergence or a shared technical artefact, and those
two are separable.

This reframes the problem from classification, where everyone is stuck, to
**longitudinal anomaly detection over sequence clusters**, a time-series and
mixed-effects modelling problem. That is a shape a strong software engineer can attack.
It is also the shape that gets structurally better as the network grows, which is why
it is a company rather than a paper.

### 4.3 Candidate architecture

| Layer | Function | Approach | Novelty |
|---|---|---|---|
| 1. Deplete | Remove host and known organisms | Alignment against human reference plus taxonomic classification against curated databases | None. Use existing. |
| 2. Translate | Find divergent homologues invisible in nucleotide space | Translated search against protein databases. Motif scanning for conserved viral proteins, notably RdRp. | Low. Use existing. |
| 3. Cluster | Group the unclassified fraction into stable trackable units | Assembly where coverage permits, otherwise read-level clustering. Requirement is cluster identity *stable across samples and time*, which is the hard part. | Medium. Not solved. |
| 4. Model growth | Detect exponential rise per cluster across sites | Hierarchical Bayesian model of cluster abundance over time, site as random effect, normalised for fecal load and sequencing depth. Changepoint detection on the growth parameter. | **High. Core contribution.** |
| 5. Score novelty | Rank whether a growing cluster is plausibly a novel human pathogen | Embed unclassified contigs using protein or genomic foundation models, measure distance to known viral space, combine with growth statistics into a ranked alert. | **High. Most likely place for external tech to give a step change (§10).** |

### 4.4 What counts as solved

**Primary metric: cumulative community incidence at first true alarm, at a fixed false
alarm rate of one per site-year.**

Baseline to beat is the SecureBio modelled figure of roughly 12 in 100,000 for a novel
pathogen at national scale. That is a system-level estimate at a given sequencing
spend, not a like-for-like algorithmic benchmark, so the first job of the harness is to
construct a fair comparison. **Do not claim to beat a number you have not reproduced
under matched conditions.**

Secondary: lead time in days over clinical detection; alert precision at top-k;
robustness when the target family is fully held out of every database and training set.

---

## §5 Phase 0 work plan

Nine months. No entity, no funding, no team, no wet lab. The principal keeps his
existing commitments. Total cash requirement is compute only, 3,000 to 5,000 EUR.

> **Single deliverable: a public retrospective detection benchmark, plus a preprint,
> plus an open-sourced simulation harness.**
>
> Not a product, no revenue. It is the credential. The principal does not have a
> biology doctorate, and in this field a rigorous public benchmark is the fastest
> available substitute. It is what makes a serious computational virologist willing to
> co-found (§11.1) and what makes a grant reviewer take a first-time applicant
> seriously.

### 5.1 Workstream A: data infrastructure

- Ingest from the public SRA BioProjects in §3.1. **Do not attempt to download
  trillions of read pairs.** Work against cloud-mirrored SRA, stream and subsample,
  design every experiment to run on a defined subset with a recorded manifest.
- Build a sample manifest layer: site, date, depth, protocol, published normalisation
  covariates. Metadata quality will limit the science more than algorithm quality will.
- Establish a fixed, versioned reference database snapshot. Database drift silently
  changes results and is a leading cause of irreproducible bioinformatics. Pin it, hash
  it, record it.

### 5.2 Workstream B: the simulation harness

The most important thing built in Phase 0 and the piece most likely to be used by
others. Method constrained by §2.1.

- **Leave-one-family-out protocol.** Select a real published unmodified human virus as
  target. Remove it and its entire taxonomic family from every reference database,
  index and training set.
- **Realistic read simulation.** Standard instrument error models matched to the
  platform and read length of the host dataset.
- **Realistic abundance.** Calibrate reads-per-sample against published estimates
  relating community incidence to relative abundance in wastewater. The Bayesian
  modelling in Lancet Microbe (2025) is the anchor. Getting this wrong invalidates
  everything downstream: highest scrutiny component in the codebase.
- **Realistic epidemiology.** Exponential growth curve with specified doubling time,
  staggered introduction across sites, shedding delay.
- **Spike into real background.** Never simulate the background. Real wastewater
  metagenomes are the substrate; only the target is synthetic in placement, never in
  sequence.

### 5.3 Workstream C: the detector

Build layers 1 to 3 from existing tools with as little original code as possible.
Spend effort on layers 4 and 5. Research-before-build applies hard here.

### 5.4 Workstream D: evaluation

- Sweep across target viruses, growth rates, site counts and sequencing depths. One
  virus proves nothing.
- Report the failure envelope honestly. Where the method fails is more scientifically
  interesting, and more credible to reviewers, than where it succeeds.
- Pre-register the analysis plan before looking at results. Costs nothing, buys a great
  deal of credibility with exactly the audience that matters.

### 5.5 Gates

Each gate is a stop-and-review with the principal. Do not proceed past a failed gate by
working harder. Escalate.

| Gate | Month | Condition | If failed |
|---|---|---|---|
| **G1** | 3 | Reproduce a published detection result on public data end to end, raw reads to reported finding. | The problem is operational competence with the stack, not science. Fix before proceeding. Do not skip. |
| **G2** | 5 | Harness produces spike-ins whose relative abundance matches published empirical estimates for known viruses at known incidence. | Calibration is wrong. Everything downstream is invalid. Stop and fix. |
| **G3** | 7 | Detector fires on the held-out target above chance, with a full ROC across at least five target viruses. | **Genuine kill point (§8.3).** Publish the negative result. |
| **G4** | 9 | Preprint submitted, harness open-sourced, benchmark reproducible from a single command by a third party. | Delay acceptable. Quality matters more than the date. |

### 5.6 What the principal does personally

- **Months 1 to 3.** Domain immersion in parallel with G1. Virology sufficient to reason
  about viral genome structure and evolution; sequencing chemistry sufficient to
  recognise artefacts; the standard tool ecosystem. Target: able to read a wastewater
  metagenomics preprint and identify its methodological weaknesses unaided.
- **Months 3 to 9.** Build. Concurrently begin the co-founder search (§11.1), because
  that person should ideally be a co-author on the preprint rather than a later hire.

---

## §6 Engineering conventions

### 6.1 Stack

| Concern | Choice | Reason |
|---|---|---|
| Pipeline orchestration | Nextflow, nf-core conventions | De facto standard in genomics. Interoperability matters more than technical merit of alternatives. A national lab can run a Nextflow pipeline on its own cluster without our help, which is the entire Phase 1 deployment model. |
| Analysis and modelling | Python | Where the libraries and the principal's fluency both are. |
| Statistical modelling | A probabilistic programming framework | Layer 4 is hierarchical Bayesian. Choose one, justify in writing, do not relitigate. |
| Environment | Containers for every step, no exceptions | Bioinformatics dependency graphs are brutal. A pipeline that only runs on the developer's machine has no value to an on-premises customer. |
| Compute | Spot and preemptible, aggressively | Budget is 3,000 to 5,000 EUR for nine months. Every expensive intermediate computed once, hashed, cached, never recomputed. |

### 6.2 Reproducibility requirements

Non-negotiable, because the deliverable is a scientific claim.

- Every tool version pinned. Every reference database version pinned and hashed.
- Every random seed set and recorded.
- Every figure in the preprint regenerable from raw inputs by a single command.
- Every experiment writes a run manifest: inputs, versions, seeds, parameters, git
  commit, output hashes.
- **A result that cannot be regenerated does not exist** and must not be reported as a
  finding.

### 6.3 Repository layout

```
docs/research/      surveys written before building
docs/decisions/     ADRs, one per non-obvious choice, with alternatives
docs/brief/         this document and its changelog
harness/            simulation harness (open-sourced at G4)
pipeline/           Nextflow workflows, layers 1 to 3
detector/           layers 4 and 5, the proprietary core
eval/               benchmark, metrics, figure generation
manifests/          run records, dataset subsets, database hashes
```

### 6.4 Data handling

- Phase 0 uses public data only. No informal acquisition of anyone's unpublished data.
- From Phase 1 the architectural rule is absolute: **customer raw sequence never leaves
  customer infrastructure.** Design for that from the first line of code. Retrofitting
  is impossible and it is a primary moat (§3.4).
- Any handling of human-derived data, including clinical residuals, triggers ethics and
  GDPR review before a single byte is touched. Escalate.

---

## §7 Domain primer

| Term | Operational meaning |
|---|---|
| **Read / read pair** | One fragment of sequence from an instrument, typically 150 bases. Paired-end reads both ends of a fragment. All volume figures here are read pairs. |
| **Metagenome** | Sequence data from everything in a sample at once. Wastewater metagenomes are dominated by bacteria and human material; human-infecting viruses are a trace component. |
| **Shotgun vs targeted** | Shotgun (untargeted) sequences everything and can in principle see the unknown. Targeted (PCR, hybridisation capture) enriches a predefined list, far more sensitive but blind to anything not on it. **Our thesis requires untargeted data.** |
| **Relative abundance** | Reads assigned to a taxon divided by total reads. The central quantity. Early detection means finding signals at one in ten million or worse. |
| **Contig** | A longer sequence assembled from overlapping reads. Needs coverage; novel pathogens often will not assemble at the abundances that matter (§4.1). |
| **Taxonomic classification** | Assigning reads to organisms by matching reference databases. Fast, and structurally blind to anything not already in the database. |
| **Translated search** | Searching in protein rather than nucleotide space. Protein sequence is conserved far longer, so this finds distant relatives nucleotide matching misses. Central to layer 2. |
| **RdRp** | RNA-dependent RNA polymerase. An enzyme essentially all RNA viruses must have, with recognisable conserved motifs. The most useful anchor for finding divergent and unknown RNA viruses. |
| **Sewershed** | The population catchment served by a wastewater collection point. The unit of observation. Size, industrial composition and flow all affect signal. |
| **Cumulative incidence** | Share of a population infected up to a given time. Our primary metric is in these terms because it determines whether response is still possible. |
| **Normalisation** | Correcting raw counts for dilution, fecal load and sequencing depth so abundances compare across sites and dates. Without it, layer 4 models rainfall rather than epidemiology. |
| **SRA / BioProject** | NCBI Sequence Read Archive, where raw public sequencing data lives. A BioProject accession groups related datasets. Our Phase 0 inputs. |
| **CLIA / CAP / IVDR** | Clinical laboratory regimes (US, US, EU). Relevant only as a reason we are *not* a diagnostics company (§1.2). |

---

## §8 Decision rules

### 8.1 Decide and proceed

Tool selection within an agreed architecture, refactoring, test writing, debugging,
literature search, drafting internal documents, compute jobs within budget, anything
reversible within an hour.

### 8.2 Stop and confirm

Requires explicit human approval before proceeding:

- Any communication leaving the organisation: emails, preprints, code releases, grant
  submissions, agency or partner contact, social posts
- Any spending, and any compute job with estimated cost above 100 EUR
- Any deletion of data, force-push, history rewrite, credential operation
- Any legal or financial step: entity formation, contracts, grant terms, hiring, equity
- Any acquisition or handling of non-public data, especially human-derived
- Any architectural choice that is expensive to reverse
- **Anything within sight of §2.** No exceptions, no urgency override.

### 8.3 Kill criteria

Stated in advance, while judgement is uncommitted, so sunk cost cannot quietly rewrite
them later.

- **G3 fails and remains failed after one honest round of iteration.** If the detector
  cannot beat baseline on our own benchmark, the §4.2 thesis is wrong. Publish the
  negative result, which is a real contribution, and stop. Do not spend a second nine
  months.
- **An open-source equivalent is published by another group.** Not automatically fatal,
  but forces explicit re-decision: are we the network and baseline layer (§3.4) rather
  than the algorithm layer, and is that still a company?
- **No credible co-founder in twelve months (§11.1).** A solo software engineer cannot
  sell this to a national public health laboratory.

### 8.4 Anti-drift

Two failure modes to actively resist, both of which look like progress.

- **Building the adjacent easier product.** There is always a general bioinformatics
  tool or a dashboard that would be simpler to build and easier to sell. Adjacent
  products that do not serve §1 are the primary way this venture dies.
- **Optimising the benchmark instead of the problem.** If the harness and the detector
  are both ours, the temptation to tune the harness until the detector wins is
  structural, not hypothetical. Mitigation: the harness is specified and frozen at G2,
  before the detector is evaluated, and the analysis is pre-registered.

---

## §9 Phases 1 to 3

Direction, not plan. Each will be rewritten before it begins, informed by what Phase 0
actually revealed.

### 9.1 Phase 1: the wedge (months 9 to 24)

- **Product.** On-premises or sovereign-cloud software installed inside a national or
  regional laboratory. Ingests their reads, returns a ranked anomaly report. Their data
  never moves.
- **Buyer.** National public health laboratories inside EU-WISH, and the HERA
  super-site programme. Entry via research collaboration with one or two labs before
  any commercial conversation.
- **Pricing.** Per-site annual licence, 30,000 to 80,000 EUR. Fifteen sites is roughly
  1M EUR recurring. Not a rocket. A durable position inside a network being built now.
- **Funding.** EU4Health and Horizon Europe first (non-dilutive, suited to a
  Spain-based entity), plus philanthropic biosecurity capital. Take grant and
  philanthropic money as long as possible. Conventional VC will push toward whichever
  product sells fastest, and that product is not the one that catches the pandemic.
- **Team ceiling.** Eight people. Principal, computational virologist co-founder, three
  or four engineers, one person who understands European public health procurement.
- **Gate condition.** §2 reviewed and signed off by an external biosecurity advisor with
  no financial interest, before the first customer deployment.

### 9.2 Phase 2: the network (years 2 to 4)

- Every site-year builds a longitudinal baseline of what is normal in that sewershed.
  It compounds and cannot be bought.
- The product only we can sell: **cross-border correlated anomaly detection.** A cluster
  rising in Madrid and Rotterdam simultaneously is categorically different from one
  rising in Madrid alone. Only the aggregator sees it. Exactly what ECDC and HERA
  structurally want and cannot build themselves.
- Extend to further data types: airport and aircraft samples, hospital residual clinical
  samples, blood supply screening. Same detector, better signal to noise.
- Follow HERA outward through WASTEWISE and Asia PGI. Each partner region is a future
  node in a network whose value is superlinear in coverage.

### 9.3 Phase 3: verification (years 4 to 8)

The Biological Weapons Convention has no verification mechanism. The 2001 protocol
negotiation collapsed and nothing replaced it. The durable blocker is that states will
not accept facility inspection, because facilities contain secrets.

**Environmental monitoring sidesteps that entirely.** Sewage is downstream of everything
and reveals nothing proprietary about what happens inside a building. A commercially
sustained, independently operated, multi-country detection network is a verification
instrument that arrives through the public health door and costs no state its secrets.

The move is to get network anomaly outputs written into international reporting
frameworks: ECDC first, WHO IHR mechanisms second, the BWC working group last. This is
diplomacy and the principal will be bad at it. Hire for it. The only thing that gets
anyone into that room is six years of visibly working infrastructure.

---

## §10 Technology watch

The right posture is constant pace toward a fixed goal, with continuous readiness to
absorb a technology that changes the cost structure by an order of magnitude. This
section exists so that when one appears it is recognised rather than missed.

### 10.1 Watchlist

| Development | Effect if it lands | Response |
|---|---|---|
| **Genomic and protein foundation models** with strong embeddings for uncharacterised viral sequence | Direct assault on layer 5 and possibly layer 3. Would let us place unclassified contigs in a learned space and measure distance to known viral diversity without reference matching. **The single most likely tenfold accelerator.** | Track continuously. Maintain a standing evaluation slot in the benchmark so any new model can be dropped in and scored within days. |
| **Cheap accurate long reads** | Resolve the assembly failure in §4.1 directly. Would restructure layer 3 and possibly make layer 4 easier. | Monitor cost per base and error rate quarterly. Keep layer 3 read-length agnostic. |
| **Better wet-lab enrichment** (host depletion, broad hybridisation capture) | **Moves the detection threshold more than any algorithm will.** Also partially threatens our thesis: better enrichment reduces the unclassified haystack. | Not a threat to resist. If enrichment improves, layer 4 works better on cleaner data. Stay collection-agnostic. |
| **Sequencing cost per base falls sharply** | More depth per site at the same spend, and more sites come online. Straightforwardly good. | Nothing to do but be positioned. |
| **Someone open-sources a working pathogen-agnostic detector** | Threatens the algorithm as differentiator. | See §8.3. Forces re-decision toward the network and baseline layer. |
| **ECDC finalises its data platform choices** | Determines integration surface for a decade. | Track actively. Being early to whatever ECDC selects is worth more than being technically better. |

### 10.2 Review cadence

- **Quarterly.** Formal review of this document. Re-verify every dated claim in §3.
  Re-score the watchlist. Bump the version and write the changelog entry even when
  nothing changed, because a review that produced no change is itself information.
- **On any gate.** Re-read §1 and §8 before the review conversation.
- **Continuously.** Whenever a session encounters evidence contradicting this document,
  raise it immediately rather than saving it for the quarterly.

---

## §11 Open questions

Unresolved. Each requires a human decision. Do not resolve autonomously.

### 11.1 The co-founder

The largest single risk. The principal is not a biologist and this is not solvable by
reading. The venture needs a computational virologist or metagenomics scientist with
publications, as a genuine co-founder rather than a later hire, ideally a co-author on
the Phase 0 preprint.

**Sequencing:** the preprint is the recruiting instrument, so a plausible order is build
far enough to have something real, then recruit, then finish and publish jointly.
Recruiting before there is anything to show is very hard; recruiting after publication
means giving away less equity for less commitment. **Open question: what is the right
point in that arc, and where does the search run?** Candidate pools include European
virus bioinformatics groups, EU-WISH participating institutions, and Spanish public
health research centres.

### 11.2 Relationship to SecureBio

Collaborator or competitor. The case for collaboration is strong: non-profit, public
data, US focus, and a European commercial operating layer is complementary rather than
substitutive. The case against is that early contact reveals the thesis before there is
anything to protect. **Recommendation, for the principal to accept or reject: no contact
before G3, full openness after.**

### 11.3 Time allocation

Phase 0 is compatible with the principal's existing commitments. Phase 1 is not
compatible with any of them. Decision due at G4 and should not be deferred past it,
because attempting Phase 1 part-time is a slower route to the same failure.

### 11.4 Jurisdiction

Entity location affects EU4Health and Horizon Europe eligibility, national co-funding,
and credibility with national laboratories. Spain has real advantages including
proximity and Spanish public health research infrastructure. Decide with an advisor
before Phase 1, not by the agent.

### 11.5 Naming

Deliberately unresolved. Naming early creates attachment to a specific framing. Name it
at G4.

---

## §12 Change protocol

- This document is version controlled in `docs/brief/` alongside the code.
- **Patch (1.0 to 1.1):** a fact corrected, a source updated, a date re-verified.
- **Minor (1.x to 2.0):** a strategy, gate, metric or phase changes.
- **Any change to §2 requires written principal approval and is logged permanently.**
  §2 may be tightened by the agent unilaterally. It may never be loosened by the agent
  under any circumstances.
- Every version bump carries a changelog entry: what changed, why, what evidence, who
  approved.

The purpose is that in three years someone can reconstruct not only what was decided
but why, and can tell the difference between a belief that was tested and a belief that
was merely never revisited.

---

## Appendix A: Source register

Load-bearing facts and provenance, as of 24 August 2026. Re-verify before relying on
any of these. Where a claim turns out to be wrong, the correction matters more than the
original.

| Claim | Source |
|---|---|
| CASPER at 49 sites across 24 cities; ~2.9T read pairs public on SRA; NAO renamed SecureBio Detection | SecureBio Detection updates, March and August 2026, securebio.org |
| Wastewater BioProject `PRJNA1247874`; nasal swab `PRJNA1379685` | SecureBio / naobservatory.org data pages |
| Read-based methods cannot separate novel from previously-seen unclassified sequences; novel pathogens assemble poorly at relevant abundance | Kantor et al., "A genome-resolved view of the wastewater RNA virome", medRxiv, June 2026 |
| Sensitivity modelling relating community incidence to relative abundance | "Inferring the sensitivity of wastewater metagenomic sequencing for early detection of viruses", Lancet Microbe, 2025 |
| Single measles infection detected by ultra-deep wastewater metagenomics | Poretsky et al., NEJM Evidence, 2026 |
| 52M USD system modelled to detect novel pathogens before ~12 in 100,000 Americans infected | SecureBio, "Scaling US pathogen detection", September 2025 |
| EU-WISH Joint Action, 25 EU/EEA countries plus Ukraine; HERA super-site tender; EpiPulse under consideration; recast UWWTD in force 1 January 2025 | ECDC wastewater-based surveillance framework; DG HERA work plan 2026 |
| WASTEWISE launched July 2026 with Africa CDC and ASLM (Ethiopia, DRC, Kenya); Asia PGI wastewater programme funded via EU4Health | ASLM announcement July 2026; HaDEA / Duke-NUS announcements June 2026 |
| Biobot lost CDC contract 2023 and Massachusetts July 2026, the latter ~400,000 USD monthly, state insourcing at ~a quarter of the cost | Boston Globe, 4 July 2026 |
| Karius multi-site study: 61% positivity, positive clinical impact in 7.3% of cases; Delve Bio running randomised CNS trial | Diagnostics 16(7):991, March 2026; GenomeWeb, February 2026 |

---

## Appendix B: Changelog

| Version | Date | Change | Evidence | Approved |
|---|---|---|---|---|
| 1.0 | 2026-08-24 | Initial issue. | See Appendix A. | Principal |
