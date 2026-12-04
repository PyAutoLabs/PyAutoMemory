# arXiv interests

The day's ten most relevant arXiv papers that are **not** strong lensing —
black holes, dark matter, galaxy formation, statistics and inference, and
whatever else the digest judges worth a look. Strong lensing has its own tier
(`arxiv-inbox.md`); nothing appears on both.

Format:

- One paper per line: `<YYYY-MM-DD> — [<Topic>] <title>`, optionally followed
  by ` — <arXiv id or URL>` (the same title/ref convention as
  `reading-queue.md`, plus the topic).
- The date is the arXiv **announcement** date the digest ran against, and it is
  what groups the file into **day batches**.
- `[<Topic>]` names the `reading-queue.md` section the ➕ button files the paper
  into — these papers span domains, so unlike the strong-lensing inbox there is
  no single destination. A topic naming no real section falls back to
  `## Interests` (`FALLBACK_SECTION` in `scripts/interests_actions.py`).
- **A backlog on the inbox's timer.** The Dashboard shows the **oldest
  un-cleared batch only**, and its 🧹 *clear* button drops that whole day and
  reveals the next — but a batch nobody clears **lapses after 7 days**
  (`INBOX_WINDOW_DAYS` in `scripts/inbox_actions.py`, reused by
  `interests_actions.py sweep`) and is swept by the nightly job. The batch is
  the unit: the whole day goes, never part of one.

  This list was built the other way — "a backlog, not a timer; nothing here
  lapses" — so that a fortnight away would be a fortnight of batches to cycle
  through rather than a fortnight of lost recommendations. The measurement
  said otherwise: of 123 papers appended, **2 reached the reading queue and 1
  batch was cleared** — a 1.6 % clearance rate, leaving 114 entries in 11
  day-batches unread. A backlog nobody walks forward through is not a backlog,
  and it makes the oldest batch — the one the Dashboard shows — the least
  relevant thing on the board. Seven days is how long a suggestion is worth
  looking at; the same rule as `arxiv-inbox.md`, applied a day at a time.
- Each paper carries the same one-tap actions as the inbox: 📄 straight to the
  PDF, ➕ add to the reading queue, 📥 intake into memory, 📑 make citeable,
  ✖️ dismiss.
- A cleared or swept batch is not lost: git history holds it. Same reasoning as
  the inbox sweep — the never-delete rule in `reading-queue.md` protects
  *reading history*, and an un-acted suggestion is not history.
- One `last digest: <YYYY-MM-DD>` line, directly below the `---`, records the
  last run of the nightly digest — **papers or none** — so an empty list says
  *which* kind of empty it is: dated today it is a genuinely quiet day, four
  days stale it means the filing is broken and papers were lost. Replaced,
  never accumulated.
- Written by PyAutoMind's `arxiv_interests.yml`. Hand edits are safe but will
  race a nightly run; prefer the Dashboard buttons.

---
last digest: 2026-12-04
2026-11-30 — [SMBHs] DAJE-JWST Spectroscopy of the Lensed Little Red Dot A2744-QSO1: A Massive Black Hole Enshrouded in Dense Gas — 2611.37914
2026-11-30 — [SMBHs] Learning to Jet: A Surrogate Subgrid Model for AGN Feedback in Cosmological Simulations — 2611.37940
2026-11-30 — [Dark Matter] The shapes and dynamical states of dark matter halos across the full mass spectrum in $Λ$CDM — 2611.36703
2026-11-30 — [Galaxy Formation / Evolution] Blue dwarf galaxies reveal the mass and environmental dependence of galaxy quenching — 2611.37226
2026-11-30 — [SMBHs] JWST/MIRI analysis of star formation and supermassive black hole growth from cosmic dawn to cosmic noon — 2611.37786
2026-11-30 — [SMBHs] The imprint of synchronized-pair seeding of LRDs with direct collapse black holes — 2611.36572
2026-11-30 — [SMBHs] Searching for Continuous Gravitational Waves with Gaia Astrometric Accelerations — 2611.36795
2026-11-30 — [Dark Matter] Cosmological Bounds on Free-Streaming Axion-like Particles from Cosmic Strings — 2611.37611
2026-11-30 — [Stats] Fisher and Bayes: accelerated gravitational-wave inference with model-informed seeding — 2611.37229
2026-11-30 — [Galaxy Formation / Evolution] Super-Resolved Merger Trees for Cosmic Dawn: Recovering Halo Assembly and Early Galaxy Populations with Machine Learning — 2611.36907
2026-12-01 — [Galaxy Formation / Evolution] Extreme, but not impossible: Self-consistent stellar population models alleviate the implausibly efficient formation of a massive quiescent galaxy at $z=4.9$ — 2611.38147
2026-12-01 — [SMBHs] Observing the First Supermassive Black Holes with JWST — 2611.39430
2026-12-01 — [Stats] Simulation-based inference for neutron star pulse profile modeling — 2611.40777
2026-12-01 — [Galaxy Formation / Evolution] A Unified View of Stellar and AGN Feedback across Galactic Mass Scales — 2611.41567
2026-12-01 — [SMBHs] Zooming Out From Magnetically-Dominated Quasar Disks: Radiation and Outflows From ISCO to Parsec Scales — 2611.38339
2026-12-01 — [Dark Matter] Extreme Ultraviolet Microlensing of Primordial Black Hole Dark Matter in the Asteroid-Mass Window — 2611.38983
2026-12-01 — [Stats] Beyond Nested Sampling: Amortized Bayesian Model Comparison for Exoplanet Atmospheres — 2611.38159
2026-12-01 — [Dark Matter] Emergence of a Steep Dark Matter Cusp at the Onset of Population III.1 Star Formation: Implications for Supermassive Black Hole Seeding — 2611.38436
2026-12-01 — [SMBHs] Starclashes: X-Ray Bursts from Relativistic Stellar Collisions near Massive Black Holes — 2611.40309
2026-12-01 — [Galaxy Formation / Evolution] A Knuckle in the Finger of God: Possible Signature of Cool Circumgalactic Outflows around DESI LRGs — 2611.38296
2026-12-03 — [Dark Matter] A deep learning measurement of self-interacting dark matter in the massive galaxy cluster A2744 — 2612.00145
2026-12-03 — [Galaxy Formation / Evolution] The Grand-Design Barred-Spiral Galaxy GWS-CC50 Hosting a Broad-Line AGN at $z=2.9088$: Implications for Giant Spiral Formation at Cosmic Noon — 2612.00144
2026-12-03 — [Dark Matter] Searching for Dark Matter Lines in the Public XRISM Archive and Prospects — 2612.00367
2026-12-03 — [SMBHs] A bound on the nanohertz gravitational-wave background from \textit{Gaia} DR3 quasar proper motions, and a forecast for DR4 — 2612.00258
2026-12-03 — [Stats] Differentiable forward modelling for field-level inference in Stage IV weak lensing surveys — 2612.00177
2026-12-03 — [SMBHs] Formation of supermassive black holes in galactic nuclei. III. Merging intermediate-mass black holes and intermediate-mass ratio inspirals as LISA probes of seed growth — 2612.00175
2026-12-03 — [SMBHs] Ultra Deep MIRI/MRS observations of GHZ2 at $z=12.34$: Insights into its starburst-dominated nature with limited AGN contribution — 2612.00237
2026-12-03 — [Dark Matter] 21 cm Signatures of Mass-varying Dark Matter — 2612.02330
2026-12-03 — [Stats] Coherent Amortized Evidence Synthesis for Hierarchical Bayesian Models — 2612.02128
2026-12-03 — [Galaxy Formation / Evolution] Brightest Cluster Galaxies in the COLIBRE Simulation: A Three-Stage Assembly History — 2612.01994
2026-12-04 — [SMBHs] Ultralight Vector Boson Constraints from Supermassive Black Hole Binary OJ 287 — 2612.04512
2026-12-04 — [SMBHs] Realistic Lightcurves and Observability of Quasars and Supermassive Black Hole Binaries in LSST — 2612.04495
2026-12-04 — [SMBHs] The red-noise model sets the significance of gamma-ray quasi-periodic oscillations in blazars — 2612.05053
2026-12-04 — [Dark Matter] Cosmological Implications of the LUX-ZEPLIN Event for Boosted Dark Matter — 2612.04498
2026-12-04 — [Stats] Conditional latent factorisation for equation discovery: Discovering interpretable stellar mass equations from representations of galaxy spectra — 2612.04541
2026-12-04 — [Stats] Finite-Sample Valid and Asymptotically Efficient Simulation-Based Inference — 2612.04938
2026-12-04 — [SMBHs] Toward an Efficient Separation of Individual Signals and Stochastic Backgrounds in Future Pulsar Timing Arrays — 2612.05433
2026-12-04 — [Galaxy Formation / Evolution] JWST Predictions for $z > 10$ Galaxies from the Renaissance Simulations -- II: Emission Lines — 2612.04529
2026-12-04 — [Galaxy Formation / Evolution] The DECam MAGIC Survey: The Spatial Distribution of Low-metallicity Stars in Dwarf Spheroidal Galaxies — 2612.04899
2026-12-04 — [SMBHs] Millimeter Synchrotron Emission from Radially Structured AGN Coronae: a Magnetic-Field Profile for IC 4329A — 2612.05249
