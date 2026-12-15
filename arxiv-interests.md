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
last digest: 2026-12-15
2026-12-09 — [SMBHs] Excluding not-quite-primordial black holes as seeds of Little Red Dots — 2612.13562
2026-12-09 — [SMBHs] Little red dots and N/O rich AGN: the concomitant evolution of a surrounding Nuclear Star Cluster and its AGB stellar winds and dust — 2612.11943
2026-12-09 — [SMBHs] Discovery of the most distant odd radio circle known to-date reveals its nature as fossil AGN lobes — 2612.12905
2026-12-09 — [Galaxy Formation / Evolution] MINERVA Medium Band JWST Photometry Reveals Two Newly Discovered Massive Quiescent Galaxies at $z\sim6$ — 2612.12028
2026-12-09 — [Stats] Simulation-Based Expectation-Maximization with Diffusion Models for Inferring Structured Backgrounds in Astronomical Images — 2612.12707
2026-12-09 — [SMBHs] Formation of a Corona-Dominated Thin Disk in a Two-temperature General Relativistic Radiation Magnetohydrodynamics Simulation — 2612.11886
2026-12-09 — [Stats] A model-independent likelihood for the DES 3x2pt analysis — 2612.13654
2026-12-09 — [Galaxy Formation / Evolution] Decrypting The Physics of Strong-Line Metallicity Calibrations with MEGATRON: The Importance of ISM Conditions Driven by Cycles of Bursty Star Formation — 2612.11966
2026-12-09 — [Dark Matter] Euclid: Data Release 1 (DR1) -- Discovery of new stellar streams in the Milky Way halo — 2612.13301
2026-12-09 — [Galaxy Formation / Evolution] A Cross-Sample Consistency Test of Baryonic Feedback with Fast Radio Burst Dispersion Measures and the Kinematic Sunyaev-Zel'dovich Effect — 2612.12200
2026-12-10 — [SMBHs] On growing massive black holes in VESTRAL: insights from high-$z$ galaxy formation simulations with a resolved interstellar medium — 2612.14071
2026-12-10 — [Dark Matter] First evidence for a light axion-like particle in the CMB — 2612.14868
2026-12-10 — [SMBHs] Nuclear X-ray--Balmer coupling and parsec-scale radio decoupling in local little red dot analogs — 2612.15003
2026-12-10 — [Dark Matter] Probing the Diffuse Gamma-Ray Background with Neural Posterior Estimation and AEGIS — 2612.14067
2026-12-10 — [SMBHs] The 1.4 μm Absorption Feature in X-ray-selected AGN and LRDs: Establishing a Stellar-population Baseline — 2612.15183
2026-12-10 — [SMBHs] Most radio galaxies never become extended — 2612.13850
2026-12-10 — [Galaxy Formation / Evolution] Bulge assembly and central star formation in massive star-forming galaxies at $z\sim1.5$ with JWST and ALMA — 2612.15386
2026-12-10 — [Galaxy Formation / Evolution] GLIMPSE-D: Both internal and environmental processes form the "Bazaar" Proto-BCG at $z=3.74$ — 2612.13863
2026-12-10 — [SMBHs] Extracting Host Dark Matter Halos of Quasars at Intermediate Redshifts: A Combined Clustering and Luminosity Function Based Approach — 2612.15322
2026-12-10 — [Stats] Fast and differentiable integrals over products of Bessel functions for cosmological inference with pylevin — 2612.15473
2026-12-11 — [Dark Matter] The Fermi 20 GeV Excess Does Not Trace Dark Matter Annihilation — 2612.15648
2026-12-11 — [Galaxy Formation / Evolution] Chaos at cosmic dawn: Constraining mass- and redshift-dependent stochasticity with high-redshift UV luminosity functions — 2612.15678
2026-12-11 — [SMBHs] Resolving the Ansky anomaly: a binary black hole model for its quasi-periodic eruptions — 2612.16799
2026-12-11 — [Stats] GlycINN: Stellar Population Inference from Optical Spectra with Conditional Invertible Neural Networks — 2612.17117
2026-12-11 — [SMBHs] Gentle feedback in M58: Jet-driven shocks couple efficiently to molecular gas — 2612.15689
2026-12-11 — [Dark Matter] The Cooling Curve is All You Need: An Effective Framework for Weakly Dissipative Self-Interacting Dark Matter and Dissipation-Accelerated Core Collapse — 2612.15647
2026-12-11 — [Stats] platypus: Cosmological Field Level Inference and Rapid Mock Generation for the Ly$α$ Forest — 2612.16179
2026-12-11 — [SMBHs] Will the real Black Hole please stand up? An Intermediate-Mass Black Hole in the Globular Cluster RZ2109 — 2612.15652
2026-12-11 — [SMBHs] Embers of Active Galactic Nuclei: Ubiquitous Luminous Infrared Echoes from Tidal Disruption Events with Quasiperiodic Eruptions — 2612.16922
2026-12-11 — [Stats] Testing Dynamical Dark Energy with the PRIYA-eBOSS Lyman-$α$ Forest Likelihood — 2612.15935
2026-12-14 — [SMBHs] MIDIS: Probing Little Red Dots at the Highest Redshifts — 2612.17552
2026-12-14 — [SMBHs] Improved Constraints on the Central Intermediate-Mass Black Hole in Omega Centauri via an Expanded High-Velocity Stellar Sample — 2612.17784
2026-12-14 — [SMBHs] Radio Properties of BBQSORS: an Object in Advanced Transition from Little Red Dot to Quasar — 2612.18864
2026-12-14 — [Dark Matter] Dark Matter Polytonality: Signatures of Fractional Self-Interacting Dark Matter on Halo Structure — 2612.17819
2026-12-14 — [Dark Matter] It's only a paper MOND: Flat megaparsec-scale rotation curves as an artifact of photometric isolation — 2612.18036
2026-12-14 — [SMBHs] The shape of broad Balmer lines in quasars: accretion, inclination, and everything in between — 2612.17577
2026-12-14 — [Stats] A posterior-predictive perspective on CMB and DESI consistency — 2612.18978
2026-12-14 — [Dark Matter] No Stream in Gaia DR4: Evidence that Ursa Major III/UNIONS 1 Is a Galaxy — 2612.18714
2026-12-14 — [Stats] Edelweiss: reversible-jump sampling of LISA Galactic binaries with learned residual-conditioned proposals — 2612.17535
2026-12-14 — [Dark Matter] SIG4: A Public SIDM Simulation Package Based on GADGET-4 — 2612.17603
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
