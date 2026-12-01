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
last digest: 2026-12-01
2026-11-25 — [SMBHs] Euclid: Discovery of a quasar at z = 8.13 hosting a 360-million-solar-mass black hole — 2611.31385
2026-11-25 — [Stats] Machine learning enables full Bayesian inference for spinning extreme-mass-ratio inspirals — 2611.31916
2026-11-25 — [Dark Matter] Enhanced spatial resolution and performance for N-body simulation of self-interacting dark matter — 2611.31364
2026-11-25 — [SMBHs] AGN feedback in the multiphase inner intracluster medium of a cosmological super-resolved galaxy cluster — 2611.31367
2026-11-25 — [SMBHs] The SDSS-V Black Hole Mapper Reverberation Mapping Project: Time-delayed Variability of a Quasar's C IV Broad Absorption Troughs — 2611.31415
2026-11-25 — [Galaxy Formation / Evolution] Resolving the Hubble Tension at $0.1σ$ with Early Dark Energy: Key Role of the Highest-redshift Galaxies from JWST Observations — 2611.32552
2026-11-25 — [Stats] Hesperos & Eosphoros: A Coupled Differentiable Forced-Photometry Operator and Forward Model for SPHEREx Spectrophotometry — 2611.33092
2026-11-25 — [Stats] Parallel and perpendicular: a two-population test with POSSUM radio galaxies confirms hint of CMB birefringence — 2611.31411
2026-11-25 — [Galaxy Formation / Evolution] The dust attenuation scaling relation in the TNG50 simulation — 2611.32592
2026-11-25 — [Stats] Symbolic Regression Diagnostics of 1D Lyman Alpha Forest Emulator — 2611.31450
2026-11-26 — [SMBHs] Black holes in little red and blue dots drive no superwinds in the first 1.5 billion years — 2611.34743
2026-11-26 — [SMBHs] Less massive black holes in faint hosts: SED fitting of Little Red Dots within the Black Hole Star scenario — 2611.33798
2026-11-26 — [Dark Matter] Black hole accretion flows as dark matter bolometers — 2611.34172
2026-11-26 — [Stats] When precision exceeds fidelity: systematic error quantification for inference with misspecified simulators — 2611.33282
2026-11-26 — [SMBHs] Radio Emission From Low-redshift Little Red Dots — 2611.34144
2026-11-26 — [Dark Matter] Towards three-dimensional dark matter mapping in the extended solar neighbourhood with Gaia Data Release 3 and deep learning — 2611.33660
2026-11-26 — [Dark Matter] State of the UNIONS: Four Milky Way companions discovered in a systematic search for northern Local Group satellites — 2611.34775
2026-11-26 — [SMBHs] AT2024dky as an Off-nuclear Tidal Disruption Event Candidate — 2611.33768
2026-11-26 — [Galaxy Formation / Evolution] The THESAN-ZOOM project: interpreting candidate Population III-enriched absorption line systems during reionization — 2611.34789
2026-11-26 — [Galaxy Formation / Evolution] Tipping the scales in Blue Jay: Dust energy balance overpredicts IR luminosity in galaxies at $z\sim2$ — 2611.34802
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
