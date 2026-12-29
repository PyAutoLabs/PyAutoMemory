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
last digest: 2026-12-29
2026-12-23 — [Galaxy Formation / Evolution] An Even Brighter Cosmic Dawn Revealed by Roman and Euclid: An $M_{\rm UV}=-22.5$ Galaxy Candidate at $z\approx 10$ — 2612.37734
2026-12-23 — [Dark Matter] Black hole seeds from self-interacting dark matter I: Gravothermal evolution, the role of baryons and velocity-dependent cross sections — 2612.37528
2026-12-23 — [Stats] Distributed sequential simulation-based inference for massive black hole binaries — 2612.37416
2026-12-23 — [Galaxy Formation / Evolution] Fast Radio Bursts as a Calibration Standard for Feedback in Cosmological Simulations — 2612.35840
2026-12-23 — [SMBHs] Constraining the Quasar Luminosity Function at \(z\sim5-6\) with ML-assisted Selection in DESI DR1 — 2612.36003
2026-12-23 — [Stats] Theory-Improved Simulation-Based Inference: Calculate What You Can, Learn the Rest — 2612.37245
2026-12-23 — [SMBHs] Fast intermediate-mass black hole growth via repeated mergers of Population III and II stellar black holes — 2612.35667
2026-12-23 — [SMBHs] Pop-III Stars and their Remnant Black Holes: The First Joint Constraints from JWST and LIGO-Virgo-KAGRA Stochastic Gravitational Wave Background — 2612.36375
2026-12-23 — [SMBHs] How isotropic is the nanohertz sky? Anisotropies and their detectability with pulsar timing arrays — 2612.36940
2026-12-23 — [Dark Matter] How fast does an orbiting companion erode a dark matter spike? Depletion timescales and dynamical friction from $N$-body simulations — 2612.37658
2026-12-24 — [SMBHs] A two billion solar mass black hole in a changing look little red dot — 2612.38301
2026-12-24 — [SMBHs] Measuring the 3D acceleration of a high-velocity star at 0.07 pc from the Galactic Center black hole: constraints on the extended mass distribution and dynamical origins — 2612.38363
2026-12-24 — [SMBHs] Infall-outflow interactions govern evolution of little red dots — 2612.39098
2026-12-24 — [Dark Matter] Dwarf Galaxy Reticulum II's MeerKAT L-Band Observation II: Constraining Axion-Like Particle Dark Matter — 2612.39170
2026-12-24 — [Stats] GFMPFE: inferring supermassive black hole binary parameters from simulated space-based detector data with gaps — 2612.38481
2026-12-24 — [SMBHs] Evolution in the UV-optical spectra of the Little Red Dots — 2612.38766
2026-12-24 — [Stats] Ultra-high-z JWST galaxy candidates: Redshift prior and likelihood choices in photometric selection — 2612.39326
2026-12-24 — [Stats] PTABlox: joint Bayesian inference of pulsar timing and noise parameters using a delayed acceptance architecture — 2612.39174
2026-12-24 — [SMBHs] Gaussian-process constraints on the metric of Sgr A* from its shadow to its stars — 2612.39122
2026-12-24 — [Galaxy Formation / Evolution] The Formation and Quenching of Bulge-Prominent Disk Galaxies in IllustrisTNG — 2612.38389
2026-12-25 — [SMBHs] Little Red Dots Reside in Low-Mass Dark-Matter Halos — 2612.39803
2026-12-25 — [SMBHs] Twelve long-period black hole binaries from Gaia DR4 and archival astrometry — 2612.41239
2026-12-25 — [SMBHs] The Ultraviolet Luminosity Function and Cosmic Evolution of Little Red Dots at \(z\sim3.0-8.5\) — 2612.40038
2026-12-25 — [Dark Matter] The Core-Cusp Problem and the Cascading Dark Matter Tower — 2612.39898
2026-12-25 — [SMBHs] Near-IR spectroscopy for DESI quasars from Roman first-look grism data — 2612.40201
2026-12-25 — [Stats] Identifying Subpopulations and Outliers in the GWTC-5.0 Binary Black Hole Merger Population With UMAP — 2612.39814
2026-12-25 — [Stats] Analytic Matter Power Spectrum Inference — 2612.40901
2026-12-25 — [Galaxy Formation / Evolution] Synthetic emission lines tracing multiphase interstellar medium and outflows in the FIRE cosmological simulations — 2612.39822
2026-12-25 — [Galaxy Formation / Evolution] Spatially resolved metallicities in galaxies during the epoch of reionization from JWST NIRSpec/MSA prism spectroscopy — 2612.41030
2026-12-25 — [Dark Matter] Galaxy-Cluster Cool Cores as Calorimeters of Evaporating Primordial Black Holes — 2612.41266
2026-12-29 — [SMBHs] A Blind X-Ray-Radio Search for Naked Wandering Black Holes in the Galaxy: Two Candidates and the AGN Background — 2612.43881
2026-12-29 — [Galaxy Formation / Evolution] A standard candle two billion years after the Big Bang — 2612.45302
2026-12-29 — [SMBHs] Search for a Gravitational-Wave Background with Gaia DR4 Quasar Epoch Astrometry — 2612.45278
2026-12-29 — [SMBHs] Magnetic Flux Tubes in Black Hole Accretion Flows and Their Role in Powering Sgr A* Flares — 2612.44336
2026-12-29 — [SMBHs] Past AGN Activity of Sgr A$^\star$ and Its Dynamical Impact on the Central Molecular Zone — 2612.44023
2026-12-29 — [Stats] Astreon: Sensor-Agnostic Self-Supervised Learning for Multi-Band Astronomical Imaging — 2612.45362
2026-12-29 — [SMBHs] How Does Radiative Cooling Modify Jet Efficiency in Magnetically Arrested Disks? — 2612.42849
2026-12-29 — [Galaxy Formation / Evolution] Predicting the Distribution of Metals in the Intergalactic Medium using a Semi-Analytical Model of Galaxy Formation — 2612.42607
2026-12-29 — [Dark Matter] Memory burden and diffuse gamma-ray limits on primordial black hole abundance: the effects of Kerr spin, two-peak and continuous mass functions — 2612.42528
2026-12-29 — [Galaxy Formation / Evolution] Euclid and Hubble Recover the Missing Size Gradient of Globular Clusters in Fornax — 2612.45308
