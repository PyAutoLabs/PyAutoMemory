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
last digest: 2026-12-31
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
2026-12-30 — [SMBHs] BEES: Ionization and gas dynamics around z~6 quasars with the JWST NIRSpec Integral Field Unit — 2612.47004
2026-12-30 — [SMBHs] Line reverberation mapping of active galactic nuclei with Gaia DR4 — 2612.47072
2026-12-30 — [Dark Matter] Can Self-Interacting Dark Matter Spikes Solve the Final Parsec Problem? — 2612.45733
2026-12-30 — [Galaxy Formation / Evolution] Stellar mass assembly in the first 700 Myr: rest-frame optical constraints at $z_\mathrm{spec} \sim 7.5-14.5$ from full-depth JWST/MIRI imaging — 2612.47134
2026-12-30 — [Stats] Differentiable, GPU-accelerated surrogates of time-domain gravitational-waveform models with romjax — 2612.46378
2026-12-30 — [Dark Matter] Broadband constraints on axion-like particle dark matter from the Coma cluster radio halo and prospects for the SKA — 2612.46947
2026-12-30 — [Dark Matter] Superradiant dark photon clouds around slowly spinning primordial black holes — 2612.45448
2026-12-30 — [SMBHs] Spotlights in the sky: a transdimensional Gaussian-Beam framework for mapping the Gravitational Wave Background with Pulsar Timing Arrays — 2612.46778
2026-12-30 — [Galaxy Formation / Evolution] Tracing Quiescent Galaxy Stellar Halo Assembly in Field and Cluster Environments Through Extended Rest-frame Color Profiles — 2612.47127
2026-12-30 — [Stats] Optimal Gaussian Approximations Can Jump in Rényi Variational Inference — 2612.45843
2026-12-31 — [SMBHs] A candidate milli-parsec-scale supermassive black hole binary revealed by optical periodic variability with a phase flip — 2612.48068
2026-12-31 — [Galaxy Formation / Evolution] Spatially resolved evidence for localized negative feedback from a low-luminosity AGN — 2612.47303
2026-12-31 — [Stats] Cosmological large-scale structure: field-level forward model — 2612.49017
2026-12-31 — [Stats] Heuristics Written by Language Models Rival Foundation Models for Galaxy Morphology — 2612.48790
2026-12-31 — [SMBHs] The nearest black hole in interstellar gas of measured density — 2612.47442
2026-12-31 — [Galaxy Formation / Evolution] Constraining the High-mass End of the Stellar Mass Function at $z\sim2$ with a Wide-area Euclid Q1 Sample of Massive Red Galaxies — 2612.48320
2026-12-31 — [Dark Matter] Constraints and forecasts on the lifetime and fraction of decaying dark matter from Planck, DESI, Pantheon+ and future redshift-space distortions — 2612.47635
2026-12-31 — [Stats] A Laplace-Transform Formulation of Galaxy Dust Attenuation: Closed-Form Star-Dust Geometry Effects for Fast SED Modeling and Inference — 2612.49034
2026-12-31 — [Dark Matter] Cuspy images and muted frame dragging of spinning black holes in spiky dark matter halos — 2612.47976
2026-12-31 — [SMBHs] Impacts of the Eddington Ratio Distribution on High-Energy Neutrino and Gamma-Ray Emission from Coronae of Active Galactic Nuclei — 2612.49088
