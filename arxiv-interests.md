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
last digest: 2026-12-21
2026-12-15 — [SMBHs] The fraction of AGN at $z \geq 5$: constraints from the DAWN JWST Archive — 2612.20217
2026-12-15 — [Galaxy Formation / Evolution] A hot-dust clock reveals host-galaxy evolution driven by quasar feedback — 2612.22524
2026-12-15 — [Dark Matter] Strong Constraints on Evaporating Primordial Black Holes and Sub-GeV Dark Matter with Interstellar H$α$ Emission — 2612.19331
2026-12-15 — [Dark Matter] How heavy can thermal self-interacting dark matter be? — 2612.19291
2026-12-15 — [SMBHs] Are "Changing-look" Active Galactic Nuclei Special in the Coevolution of Supermassive Black Holes and their Hosts? III. Statistics of a Large Sample — 2612.21884
2026-12-15 — [Stats] Inferring Halo Mass from Member Galaxies Using Conditional Luminosity Functions and Application to the Milky Way — 2612.22269
2026-12-15 — [Dark Matter] (Non-)Convergence of the Small-Scale Ly$α$ Forest Flux Power Spectrum at $z = 4-5$ in Blue Tilt Cosmologies — 2612.19251
2026-12-15 — [SMBHs] Deceleration of a fast quasar outflow on kiloparsec scales — 2612.21954
2026-12-15 — [SMBHs] DIVER: Nitrogen Enrichment and High-density Ionized Gas across Galaxies, AGNs and LRDs — 2612.19264
2026-12-15 — [Galaxy Formation / Evolution] Quiescent Maximus: A first look at the most massive quiescent galaxies with Roman — 2612.22850
2026-12-16 — [SMBHs] Little Red Dots and Other Overmassive Black Holes from Primordial Black Hole Seeds: A Two-Stage Model for Structure Formation — 2612.23169
2026-12-16 — [Stats] CMB cosmology with simulation-based inference — 2612.25086
2026-12-16 — [Stats] A necessary and sufficient criterion for live-point independence in MCMC-based nested sampling — 2612.23250
2026-12-16 — [Dark Matter] Evolution of galactic halos with collisionless and self-interacting dark matter — 2612.23149
2026-12-16 — [Stats] pop-cosmos: Bayesian spectral energy distribution modeling for all KiDS weak-lensing sources — 2612.23151
2026-12-16 — [Galaxy Formation / Evolution] Searching for Population III stars: first constraints from a JWST/NIRSpec IFU survey around massive galaxies at reionization — 2612.24664
2026-12-16 — [SMBHs] Expedited growth of intermediate-mass black holes fed by repeated tidal disruption of stars — 2612.23485
2026-12-16 — [SMBHs] Little Red Dots in the Mid-Infrared: Diversity and Clues to Their Physical Origins — 2612.23124
2026-12-16 — [SMBHs] The exceptional properties of the changing-look AGN SDSS J160339.42+142047.7: runaway supermassive black hole, binary, or warped-disk instability? — 2612.24506
2026-12-16 — [SMBHs] Learning AGN Properties from Redshift to Black Hole Mass with Low-Resolution Gaia XP Spectra — 2612.25090
2026-12-17 — [SMBHs] From seeds to supermassive black holes: observational diagnostics of black hole seeding at high redshift — 2612.27207
2026-12-17 — [SMBHs] Multi-band Extended Emission in CEERS Little Red Dots — 2612.25810
2026-12-17 — [SMBHs] Undermassive Host Galaxies in Three $z\sim7.5$ Quasars from Information-Preserving Resampled JWST Imaging — 2612.25384
2026-12-17 — [Stats] Bayesian Agentic Equation Discovery for Marginalizing over Uncertain Subgrid Physics — 2612.25370
2026-12-17 — [SMBHs] The MandelZoom project III: intermediate-mass black hole growth regulated by stellar feedback and AGN jets from accretion disc to circumgalactic scales — 2612.26735
2026-12-17 — [Dark Matter] A dark matter halo in NGC 6397? The role of tides and stellar distances — 2612.27219
2026-12-17 — [Stats] Uncovering the intergalactic medium temperature in quasar proximity zones during reionisation with machine learning — 2612.27122
2026-12-17 — [Dark Matter] Ultracompact minihalo abundances and their implications for primordial black hole formation — 2612.25296
2026-12-17 — [SMBHs] From Quenching to Fueling: How Supernova Feedback Shapes Black Hole Accretion in Galactic Nuclei — 2612.25353
2026-12-17 — [SMBHs] BAQARO II: Reproducing Quasar Proximity Zones at $z\approx6$ with Stochastic Lightcurves — 2612.25312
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
