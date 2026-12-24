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
last digest: 2026-12-24
2026-12-18 — [SMBHs] Beyond Little Red Dots: a RUBIES Census of Broad-line AGN at $3<z<9$ — 2612.29432
2026-12-18 — [SMBHs] Quasars probing Little Red Dots: no strong MgII absorption 56 kpc from a broad-line AGN at z=4.7 — 2612.29135
2026-12-18 — [Stats] Normalizing Flow Reionization Likelihood for Cosmological and Astrophysical Constraints — 2612.29400
2026-12-18 — [Stats] Batched nested sampling with adaptive differential-evolution moves — 2612.27379
2026-12-18 — [Stats] Simulation-based inference of the galaxy-halo connection with kNN statistics in deep photometric surveys — 2612.29401
2026-12-18 — [Dark Matter] Simulation Based Inference Constraints on the Milky Way - LMC System using Gaia DR4 — 2612.27403
2026-12-18 — [SMBHs] Seeding the First Galaxies through Primordial Black Hole Clustering — 2612.29289
2026-12-18 — [Dark Matter] Following the Tracks: A Priority Sample of Via Machinae Stellar Stream Candidates — 2612.27468
2026-12-18 — [SMBHs] The Role of the Bulge Potential in SMBH Growth during Galaxy Mergers — 2612.29174
2026-12-18 — [SMBHs] Stirring the Heart of the Fountain: JWST's View of Black Hole-Driven Jets, Shocks, and Star Formation in Abell 2597 — 2612.29438
2026-12-21 — [SMBHs] ASPIRE z>6.5 Quasar Host Galaxy Sample: Diverse Host Galaxies, the Black Hole-Host Relation, and Multiwavelength Multiscale Analysis — 2612.31041
2026-12-21 — [SMBHs] OpenOrbit: Four million binaries and 45 black hole candidates from Gaia DR4 astrometry — 2612.30798
2026-12-21 — [Stats] Robust neural inference for gravitational waves through test-time adaptation — 2612.31042
2026-12-21 — [Stats] Probabilistic Reconstruction of Cosmic Fields from Galaxy Point-Cloud Data — 2612.30936
2026-12-21 — [SMBHs] The transition from supernova- to AGN-feedback dominated phase in CROCODILE simulation — 2612.30099
2026-12-21 — [SMBHs] Photospheric inverse-Compton cooling sets a parsec-scale radio escape threshold in little red dots — 2612.29858
2026-12-21 — [Dark Matter] Searching for Ultralight Dark Matter with Pulsar Timing Correlations as a Smoking Gun — 2612.31329
2026-12-21 — [SMBHs] Tidal disruption events as probes of supermassive black-hole binarity: the case of AT2018fyk — 2612.31160
2026-12-21 — [Galaxy Formation / Evolution] A unified galaxy model for UV and H$α$ emission at z > 4 from JWST to Roman and SPHEREx — 2612.29528
2026-12-21 — [SMBHs] The Protocluster Environments of Little Red Dots — 2612.29499
2026-12-22 — [SMBHs] A Truncated Disk is Revealed by Light Echoes from an Active Supermassive Black Hole — 2612.33410
2026-12-22 — [SMBHs] From Light Seeds to Quasars via Little Red Dots — 2612.35148
2026-12-22 — [Dark Matter] Self-Interacting Dark Matter in the First Billion Years — 2612.33782
2026-12-22 — [Dark Matter] Evidence for a Hierarchy of Gravitational Deficits in Milky Way Dwarf Spheroidals — 2612.35316
2026-12-22 — [SMBHs] First observational appearance of the continuum spectrum of the accretion disc in a sub-Eddington super massive black hole — 2612.32493
2026-12-22 — [Stats] Schwarzschild Orbit-library Modeling with an Order of Magnitude Fewer Models: Adaptive Gaussian-process Sampling — 2612.33590
2026-12-22 — [Stats] Accelerated cosmological model comparison with DISCO — 2612.34949
2026-12-22 — [Dark Matter] Persistence of Warm Dark Matter Signatures in $z=6$ Quasar Proximity Zones in a Photoheated Intergalactic Medium — 2612.31493
2026-12-22 — [Dark Matter] Dark Matter Constraints from Cosmological Matter Power Reconstruction — 2612.32967
2026-12-22 — [Dark Matter] Carpe Diem! 28 Hours of Roman Observations of the Large Magellanic Cloud: Eight Microlensing Candidates and Dark Matter Constraints — 2612.34368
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
