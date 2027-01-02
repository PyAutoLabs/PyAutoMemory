# Compilation log

Append-only record of what was done to this wiki, by whom, and when.

---

## 2026-05-22 — Scope expansion + sibling sub-wikis

**By:** Claude (Opus 4.7, PyAutoLabs feature/pyautopaper-wiki-expansion
session).

**What changed in `lensing_wiki/` itself**

- Added new source-collection pages:
  - `sources/pyautolens-papers.md` — PyAutoLens-self / lead-author
    works pulled from `PyAutoLens/` folder and root-level singletons
    (1807.05566, AutoLens.pdf, autolens_paper1_resubmit*, MN-* proofs,
    RusuMNRASProof).
  - `sources/frb-lenses.md` — `FRBLenses/` (3 papers).
  - `sources/weak-lensing.md` — `WeakLensing/`, `WeakLensingHaloShape/`,
    root `Mandelbaum2018*`.
  - `sources/wdm-and-lya.md` — `Lyman_Alpha_Forest/` papers and stream
    gaps.
  - `sources/reviews-and-summaries.md` — `Summarys/` folder.
- Extended existing source pages:
  - `sources/interferometric-lensing.md` — added `uvplane/` papers.
  - `sources/cluster-lensing.md` — added `Clusters/`, root cluster
    PDFs (Postman2012Abell, Abell1201XRay, Harvey2015*).
  - `sources/dark-matter-substructure.md` — added 11 `Substructure/`
    papers.
  - `sources/gr-cosmology.md` — added root `Planck2015.pdf` and
    `LSS/Lee2016_DM_Evinronments_Bolshoi_Planck.pdf`.

**Sibling sub-wikis created at repo root**

- `smbh_wiki/` — supermassive black holes (44 SMBHs/ PDFs + GWB/).
- `cti_wiki/` — Charge Transfer Inefficiency (40 CTI/, 5 Euclid/,
  root Euclid TP + Henk).
- `methods_wiki/` — statistical and computational methods (Stats,
  GaussianLinearModels, PPLs, Deep Learning, Software, Simulation,
  root NUFFT / PolyChord / MessagePassing / BigData / imfit / Profit
  / PyLops + Medical).
- `galaxies_wiki/` — galaxy formation and evolution (MassiveEllPaper,
  Ellipticals, Bulge_Disk_Decomp, LightProFFits, IFUs, Manga, COSMOS,
  StellarHalos, High_Redshift_galaxies, Dark_Matter_Geometry,
  AndrewSuggests, UnRead, SpiralsMorph, Collaborations, plus most
  root-level singletons).

Each sibling sub-wiki has its own `CLAUDE.md` (inherits schema from
`lensing_wiki/CLAUDE.md`, diverges on `## Scope`), `index.md`,
`log.md`, plus initial concept / entity / sources content.

**Top-level repo restructure**

- New `PyAutoMemory/index.md` — top-level map of all sub-wikis +
  reading queue.
- `PyAutoMemory/README.md` rewritten to describe the multi-wiki layout.
- `admin_jammy/papers.md` moved to `PyAutoMemory/reading-queue.md`
  with a header explaining the move. References fixed in
  `PyAutoPrompt/README.md`, `admin_jammy/README.md`,
  `admin_jammy/claude.md`, and (un-versioned local file)
  `PyAutoLabs/CLAUDE.md`.

**PDF removal (separate commit, same day)**

After backup-location confirmation, all in-repo PDFs were removed
(~615 files across the historic folders). The `File:` line in every
stub is the archival anchor for restoration. Preserved: all `.bib`,
`.sty`, README.md, the no-extension reference files (`Hubble1926.321H`,
`devaucoleurs1948.247D`, `CTI/Hall1952Theory`, etc.), and
`Medical/Liu2024CUPRCT.htm`.

**Status of new stubs**

All entries created in this build are `status: stub` — filename-inferred
summaries, not yet verified against PDFs. Same convention as the
initial 193-paper build.

**Provenance**

Total wiki coverage after this build: ~615 papers across 5 sub-wikis.

---

## 2026-05-22 — Initial build

**By:** Claude (Opus 4.7, PyAutoLens AI-assistant wiki bootstrap session).

**Scope of build:** Strong_Lens (~170 PDFs), Substructure (11), StrongLensCluster (3),
Dark_Matter_Detection (2), DarkMatterModels (5).

**What was created**

- `CLAUDE.md` — schema, page types, naming, cross-reference conventions.
- `index.md` — top-level navigation.
- `concepts/*` — topical concept hubs synthesising the field (lens equation,
  mass models, substructure, time-delay cosmography, degeneracies, source
  reconstruction, lens finding, deep learning, cluster lensing, etc.).
- `entities/*` — SLACS, BELLS, H0liCOW, TDCOSMO, Euclid Q1, HFF, Abell 1201,
  Cosmic Horseshoe, PyAutoLens, lenstronomy, SLaM pipeline, Space Warps.
- `sources/*` — per-topic bibliography stubs. One section per paper. All
  per-paper summaries in this initial build are inferred from filenames
  plus general field knowledge and are marked `status: stub`. They are
  **not yet verified against the PDF**.

**Known gaps / explicit TODOs**

- Every source-stub is unread. The PyAutoLens assistant should treat the
  summary lines as priors, not facts, until the corresponding PDF has been
  read and the stub upgraded to `status: drafted`.
- A handful of filenames are ambiguous (typos, generic dates, working
  drafts like `1901.07801.pdf`, `detections_stochastic_no_zeros.pdf`,
  `MN-24-0938-MJ_Proof_hi.pdf`); these are listed under
  `sources/unclassified.md` for manual triage.
- Adjacent folders (`WeakLensing/`, `Ellipticals/`, `Bulge_Disk_Decomp/`,
  `Deep Learning/`, `Stats/`, `IFUs/`, `SMBHs/`, root-level `AutoLens.pdf` &
  `autolens_paper1_resubmit_*.pdf`) contain material a PyAutoLens
  assistant would benefit from. User chose to defer ingesting these in
  this build. To extend later, follow the procedure in `CLAUDE.md`.

**Provenance note**

The format follows Karpathy's LLM Wiki pattern (April 2026 gist): raw PDFs
are immutable, the wiki layer is compiled and cross-linked, and the
schema lives in `CLAUDE.md` so the maintaining LLM has a stable contract.

---

## 2026-06-22 — Added canonical citation metadata

**By:** Codex (maintainer session).

Added the repository-wide canonical BibTeX and alias layer, validation tooling, and compact
claim-support schema inherited by every sub-wiki. Migrated the verified lens-finding and
Euclid Q1 entries without retaining local PDF paths or abstract summaries.

---

## 2026-06-22 — Migrated lensing transient citations

Verified and migrated the two lensed-supernova and three plasma-lensing entries to compact
claim support. Corrected the legacy Rydberg and Rogers labels and updated the lensed-supernova
concept references without retaining local PDF paths.

---

## 2026-06-22 — Migrated microlensing IMF citation

Verified the Jiménez-Vicente & Mediavilla lens-galaxy IMF paper and replaced its misspelt,
filename-derived stub with compact claim support and canonical citation metadata.

---

## 2026-06-22 — Migrated specific-lenses citations

Verified and migrated the dynamic plasma-lens inversion, resolved-kinematics source
reconstruction, and WGD 2038-4008 cross-code comparison entries. Replaced three materially
incorrect filename-derived summaries with bounded claim support.

---

## 2026-06-22 — Migrated WDM and Lyman-alpha citations

Verified and migrated the Viel and Iršič Lyman-alpha WDM constraints and the Bonaca GD-1
stream-perturber analysis, preserving their distinct probes and assumption-dependent limits.

---

## 2026-07-13 — Added GIGA-Lens and Herculens differentiable-modelling papers

Added 9 canonical BibTeX entries to `bibliography/pyautomemory.bib`:
- **GIGA-Lens** (GPU forward-model Bayesian): `Gu2022` (code paper, 2202.07663),
  `Huang2026` (GIGA-Lens 2.0, 2606.30633), `Huang2025` (DESI Strong Lens Foundry I,
  2502.03455), `Urcelay2025` (compact-group lens, 2412.04567).
- **Enzi RTU grids**: `Enzi2026` (2606.30620) — the published ray-guided
  transformed-uniform / smooth-CDF formulation behind our rectangular-pixelization
  spline meshes.
- **Herculens** (differentiable, JAX): `Biggio2022` (neural-field potentials,
  2210.09169), `Galan2023` (COOLEST standard, JOSS 8/5567), `Galan2024`
  (El Anzuelo JWST cluster arcs, 2402.18636), `Galan2024a` (systematic-biases
  cross-method comparison, 2406.08484). Existing `Galan2021`/`Galan2022` already
  covered SLITronomy + the Herculens code paper.

New entity pages `entities/gigalens.md` and `entities/herculens.md` (registered in
`index.md`). GIGA-Lens source entries added to `sources/lens-modeling-methods.md`;
Enzi RTU entry added to `sources/source-reconstruction.md` and cross-linked to the
`RectangularSplineAdapt{Density,Image}` discussion in
`../methods_wiki/concepts/autodiff-implicit-diff.md` (`Enzi2026` key wired in).

Also added (by request) two adjacent modelling papers, labelled by the code they
actually use — **not** Herculens: `Ding2025` (CASSOWARY 19, 2504.11445, PyAutoLens
group-scale application) and `Acebron2024` (2410.01883, GLEE cluster extended-arc
surface-brightness modelling), both as source entries in
`sources/lens-modeling-methods.md`.

Dropped only the H0pe SN-host paper (2510.20561): Galan-led but Herculens use
unconfirmed.

## 2026-08-20 — Vincken 2026 placeholder; dolphin logged retroactively

**By:** Claude (Opus 5, PyAutoLabs `vincken-2026-bib-placeholder` session,
PyAutoMemory#39).

- **`Vincken2026` — placeholder, not a verified entry.** Euclid DR1 strong lens
  finding network comparison (Euclid Collaboration: Vincken et al., in
  preparation). Recorded **generically** — author/year/topic only, no title or
  author list — because this repo is public and the only available copy is an
  unpublished Euclid Consortium draft. Added to `bibliography/pyautomemory.bib`
  as `@unpublished` and to `sources/lens-finding.md` beside the Q1 Discovery
  Engine A/B/C entries, with an explicit "no claim verified" guard.
  **Pending:** replace the TODO title/reference with verified metadata (title,
  arXiv ID, DOI, author list) and real `**Supports:**` claims once the paper is
  on arXiv.
- **`Shajib2025dolphin` — logged retroactively.** The dolphin automated
  forward-modelling pipeline (arXiv:2503.22657) was added to the bibliography
  and `sources/lens-modeling-methods.md` during the #34/#36 wiki-hygiene pass
  but never recorded here. No content change; this line closes the log gap.

---

## 2026-09-17 — Unverified import seed split out of `sources/`

**By:** Claude (Opus 5, PyAutoMemory seed-split task).

**What changed:** 1 page (5 entries, 97 lines) moved from `sources/` to `seed/`: `unclassified`. Every
entry on them is a filename-inferred stub from the 2026-05 PDF import whose
canonical key still reads `TODO — no unique match found`, so none of it is
citeable and none of it was ever claim-verified. `sources/` now holds only
pages with at least some verified support; `seed/` holds the raw import
waiting for it.

**Nothing was deleted or rewritten** — the pages moved, their `[[sources-…]]`
references became `[[seed-…]]`, and each index gained one *Seed (unverified
imports)* line saying what they are. Promoting an entry means verifying the
paper, adding its canonical key to `../../bibliography/pyautomemory.bib`, and
moving the section into the matching `sources/` page.


## 2026-10-10 — Li composite lens models

Verified arXiv:2602.20889v2 and arXiv:2607.08576v1 and added canonical
bibliography entries `Li2026Jackpot` and `Li2026WFI2033`. Added concise claim
support in the bulge–halo and time-delay source collections. Explicitly
distinguished the WFI2033 cosmological-prior analysis from its exploratory
H0 inference, which does not yield a robust standalone constraint. No PDFs
were stored in the repository.


## 2026-10-11 — DSPL references for the Euclid manuscript

- Added missing canonical entries `Sahu2025DSPL` (ApJ 991, 72) and `EuclidQ1DSPL` (A&A 711, A29), checking DOI, arXiv ID, and title for duplicates.
- Added compact support and scope notes in `sources/gr-cosmology.md`, distinguishing the AGEL cosmography measurement from the Euclid Q1 candidate-discovery and modelling study.
- Verified against arXiv:2504.00656, arXiv:2503.15327, and their published records. Author confirmed that “Sheu” meant Sahu and that the Li reference was the Euclid Q1 paper.

## 2026-10-21 — Catch-up since 2026-10-16

**intake:** none.

**cite** (canonical bib entry + compact stub, verified against arXiv; no journal record yet):
- `Fung2026` (arXiv:2608.21253) — model-independent substructure detection with JWST star-cluster constellations → `sources/dark-matter-substructure.md`.
- `Williams2026Shape` (arXiv:2609.27147) — shape degeneracies behind differing cluster mass maps → `sources/degeneracies-systematics.md`.
- `Roche2026` (arXiv:2608.30079) — host dependence and line-of-sight effects on cluster GGSL → `sources/cluster-lensing.md`.
- `Lovick2025` (arXiv:2509.13307) — GPU-accelerated nested sampling for cosmological model comparison → `../methods/sources/samplers.md` (no lensing home; logged in the methods log too).

**queue:** none added. The four existing `reading-queue.md` lines were marked `DONE 2026-10-21` in place.

## 2026-11-08 — SIDM / dark-matter group (queue-intake #121, #128 + two queue lines)

Filed by hand from a Claude Code session because the queue-intake workflow failed for #121 and #128. Metadata was checked against the arXiv and publisher listings via web search; arXiv and A&A could not be fetched directly from the session, so author lists stop at the confirmed lead authors (`and others`).

**cite:**
- `Rihtarsic2026` (arXiv:2601.22245; A&A 710, A207) — JWST Bullet Cluster lens model → `sources/cluster-lensing.md`. Human note kept: the target dataset for PyAutoLens-JAX cluster modelling (#128).
- `Gilman2026SIDM` (arXiv:2609.35974) — 29 JWST quads hint at SIDM → `sources/flux-ratios.md`. Human note kept: the go-to SIDM lensing citation (#121).
- `Zeng2023` (arXiv:2310.09910) — core collapse of SIDM subhaloes → `sources/dark-matter-physics.md`.
- `Zhong2023` (arXiv:2306.08028; MNRAS 526, 758) — baryons accelerate SIDM gravothermal evolution → `sources/dark-matter-physics.md`.

**queue:** the four `reading-queue.md` lines were marked `DONE 2026-11-08` in place.


## 2026-11-13 — Catch-up since 2026-11-08

`/catch_up lensing`: 103 candidates (queue 85, inbox history 13, arXiv gap-fill 5), human-confirmed tiers. Every entry was verified against the arXiv API; claims are scoped to the abstracts. No journal record yet unless noted.

**intake** (full section):
- `EuclidDR1EclipseC` (arXiv:2611.15888) — ECLIPSE C, PyAutoLens-JAX modelling of the DR1 candidates → `sources/pyautolens-papers.md`.
- `EuclidDR1EclipseA` (arXiv:2611.15883) — ECLIPSE A, DR1 strong-lens catalogue → `sources/lens-finding.md`.
- `EuclidDR1EclipseB` (arXiv:2611.15886) — ECLIPSE B, DR1 discovery pipeline → `sources/lens-finding.md`.
- `EuclidDR1EclipseD` (arXiv:2611.15877) — ECLIPSE D, photo-z and lens census → `sources/lens-statistics.md`.
- `Sonnenfeld2026` (arXiv:2610.19835; EPJ Plus 141, 1099) — strong lensing with Euclid review → `sources/reviews-and-summaries.md`.
- `Johnson2026DoublePlane` (arXiv:2611.09856) — mass-sheet degeneracy in double-plane lenses → `sources/degeneracies-systematics.md`.
- `Bowden2026` (arXiv:2611.15714) — compound-lens MSTs bias DSPL distance ratios → `sources/degeneracies-systematics.md`.
- `Tajalli2026` (arXiv:2608.20454) — scales on which lensing constrains low-mass perturbers → `sources/dark-matter-substructure.md`.
- `vandenBosch2026` (arXiv:2611.09546) — transient lensing of core-collapsing SIDM haloes → `sources/dark-matter-physics.md`.

**cite** (compact stub):
- `EuclidDR1NISPArcs` (2611.15891), `Geng2026` (2611.14229) → `sources/lens-statistics.md`.
- `Li2026HSCDESI` (2611.07524) → `sources/lens-finding.md`; `Normann2026` (2611.14678) → `sources/specific-lenses.md`.
- `Treu2026Review` (2610.19598) → `sources/time-delay-cosmography.md`.
- `Holloway2026` (2609.21699), `Ballard2026` (2609.08573) → `sources/gr-cosmology.md`.
- `Knabel2026` (2609.03089), `Mozumdar2026` (2609.09411) → `sources/kinematics.md`; `Johnson2026LOS` (2609.11652) → `sources/external-shear-los.md`.
- `Li2026SIDMStars` (2611.14800) → `sources/dark-matter-physics.md`; `Keeley2025` (2511.07765) → `sources/flux-ratios.md`; `Campbell2026` (2607.02663) → `sources/deep-learning-lensing.md`.
- `Paic2026` (2609.34305), `Meena2026` (2609.08649; J. Astrophys. Astron.) → `sources/lens-modeling-methods.md`; `Oguri2026` (2611.08630) → `sources/cluster-lensing.md`.

**queue:** at the human's request, filed papers stay on the reading list. The 12 promoted queue lines were left open, not marked DONE. Open lines were appended for the 13 newly filed papers that were not already queued and for 3 queue-tier papers (2611.12448, 2611.08633, 2611.15056). 9 off-topic queue lines were skipped and left untouched.

## 2026-12-24 — Lessons from finished work (Consolidation batch 1)

Two lessons accepted by the human: one each in
[[external-convergence-shear]] and [[cluster-lensing]].

The lessons and their independent review are in
[the batch](https://github.com/PyAutoLabs/PyAutoBrain/tree/main/docs/research/consolidation_batch_2026_12).
Each lesson links its records.

## 2026-12-24 — Consolidation is now software only

Batch 1 ran under an earlier scope that also covered scientific records. The human
has since limited Consolidation to software work.

- **Removed**, at the human's request: the SLACS shear lesson in
  [[external-convergence-shear]], because it is a scientific result. Its evidence
  is in the Cortex's `galaxy_sightlines` ledger, and its wording is in the batch.
- **Kept:** the Lenstool lesson in [[cluster-lensing]]. It is about software, since
  it guides point-source development.

Consolidation no longer adds to this wiki or maintains it.

## 2026-12-29 — Mass-sheet degeneracy corrected (Reflection)

A Reflection review of [[mass-sheet-degeneracy]] made eight findings. The human
accepted all eight. The findings are in PyAutoMind's `batches/reflection/`, and the
[review](https://github.com/PyAutoLabs/PyAutoBrain/tree/main/docs/research/reflection_mass_sheet_degeneracy_2026_12_29)
is in PyAutoBrain.

- **Wrong scaling:** the source size and time delays scale by λ, not (1 − λ), in
  [[mass-sheet-degeneracy]].
- **Wrong history:** the 2020 H0 near Planck came from adding SLACS lenses, not from
  relaxing the power law, and its authors have withdrawn it. Corrected there and in
  [[time-delay-cosmography]], [[tdcosmo]] and [[hubble-tension]].
- **Einstein radius:** a mass sheet does not rescale it ([[einstein-radius]]).
- **Limits, not closes:** what each kind of data can say about the degeneracy is now
  stated in [[mass-sheet-degeneracy]] and [[kinematics-and-lensing]], with two routes
  added. Multipoles are no longer offered as enough freedom for H0
  ([[time-delay-cosmography]]).
- **Beyond the findings:** [[hubble-tension]] and [[source-reconstruction]] repeated
  related errors and were corrected too.
- **Filed:** `TDCOSMO2025`, `TDCOSMO2026` (`sources/time-delay-cosmography.md`) and
  `Knabel2024` (`sources/kinematics.md`). `Birrer2020` was upgraded from a title-only
  entry. The parts of each paper that bear on these claims were read, not every section.

## 2026-12-31 — Dark matter substructure and lens finding corrected (Reflection)

Two Reflection reviews made 16 findings, eight on each topic. The human accepted all 16. The
findings are in PyAutoMind's `batches/reflection/`.

Dark matter substructure:

- **Wrong formula:** the warm-dark-matter cutoff falls with particle mass, it does not rise
  ([[dark-matter-physics]]).
- **Wrong observable:** arcs show a change in surface brightness, not "convergence + flexion"
  ([[dark-matter-substructure]]).
- **Out of date:** SIDM haloes can core-collapse after forming a core, and 29 JWST quads mildly
  prefer such haloes ([[dark-matter-physics]], [[dark-matter-substructure]]).
- **Added:** report the projected mass inside the robust radius beside M and c.
- **Marked as not checked:** the three listed detections, the older warm-dark-matter limits, and
  the line-of-sight fractions ([[gravitational-imaging]], [[line-of-sight-effects]],
  [[external-convergence-shear]]). Powell 2020, credited with SDSSJ1430, reports no detection.

Lens finding:

- **Wrong density:** the old range fitted DES only. Replaced by the Collett 2015 forecasts and
  the Euclid DR1 counts ([[lens-finding]]).
- **Wrong method:** Ringfinder uses two-band difference imaging, not PSF subtraction.
- **Narrowed:** the finder is one part of the selection function; a calibrated score is not a
  calibrated selection function; networks rank and people vet; a candidate is not a confirmed
  lens; and no fair comparison of people and networks on rare types was found.
- **Removed:** "Holloway 2024 uses this stack on DES sample" ([[lens-statistics]]).

- **Filed:** `Collett2015` and `Jacobs2017` (`sources/lens-finding.md`) and `Tajalli2025`
  (`sources/dark-matter-substructure.md`). Upgraded: `Powell2020`, `Tran2022`, `Gilman2026SIDM`,
  `Keeley2025` and `EuclidDR1EclipseB`. The parts of each paper that bear on these claims were
  read, not every section.
- **Beyond the findings:** [[interferometric-lensing]] also credited Powell 2020, with making
  subhaloes detectable down to 10⁶ M_⊙. The paper names that as future work. Corrected at the human's
  request.
- **Still to read:** Vegetti 2010, Minor 2021 and Vegetti 2012 for the detections; Despali 2018
  and He 2021 for the line-of-sight fractions; Maresca 2021 for the pseudo-Jaffe statement.

## 2027-01-02 — Lens statistics, time-delay and cluster pages corrected (Reflection)

Three Reflection reviews made 23 findings: eight on lens statistics, eight on time-delay
cosmography and seven on cluster lensing. The human accepted all 23 and asked for one to be
shortened. The findings are in PyAutoMind's `batches/reflection/`.

Lens statistics:

- **Missing step:** the population model had no selection term, and its per-lens prior was worded
  wrongly ([[lens-statistics]]).
- **Added:** what a large sample cannot measure, the Euclid DR1 counts, and the unsettled state of
  mass-slope evolution.
- **Unsupported:** the Sonnenfeld series as an analysis of HSC lenses, and a measured HSC selection
  function ([[lens-statistics]], [[hsc-survey-lenses]]).
- **Wrong citation:** parts I and II of the series shared one key and DOI. Part I is now
  `Sonnenfeld2021I`, and `Sonnenfeld2021` is part II. Only the two source entries used the old key.

Time-delay cosmography:

- **Added:** the PSF and the accuracy of kinematics as requirements for H0, and the expansion history
  which H0 needs ([[time-delay-cosmography]]). The H0 values for other cosmologies are only in the
  `TDCOSMO2026` entry, as the human asked.
- **Corrected:** ψ was called the deflection (it is the potential), and both distances were said to be
  measurable (only one combination is).
- **Unsupported, now removed or replaced:** that a good fit makes H0 safe from multipoles
  ([[multipoles]]); that Grillo 2018 is a measurement of H0, and that supernovae are "the cleanest"
  probe ([[lensed-supernovae]]); the old forecast numbers ([[hubble-tension]]); a fixed sign for the
  change in delays under an SPT ([[source-position-transformation]]).

Cluster lensing ([[cluster-lensing]]):

- **Added:** how far mass maps and magnifications agree between models, what one time delay gives,
  and free-form and hybrid models. MARS is free-form.
- **Narrowed:** cosmology from several source redshifts rests on the mass model. The
  self-interaction tests are now separate, each with its limits.
- **Marked as not checked:** both uses of Chirivì 2017 (also [[line-of-sight-effects]]), the
  magnification range credited to Atek 2015, and "Jullo 2008". The statement on JWST has no source.

- **Filed:** `Sonnenfeld2021I`, `Jiang2026`, `AlZaif2026`, `Raney2020`, `Caminha2022`, `Cha2022` and
  `Jee2026`. Upgraded: `Sonnenfeld2022`, `Geng2025`, `Grillo2018`, `Treu2026Review` and
  `TDCOSMO2026`. The parts of each paper that bear on these claims were read, not every section.
  Part I of the Sonnenfeld series was not read.
- **Still to read:** the DR1 catalogue paper (arXiv:2611.15883), TDCOSMO VII (arXiv:2112.03932),
  Jullo 2010, Chirivì 2017, a paper on SIDM core sizes, and the five papers added to the reading
  queue.
