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
last digest: 2026-12-11
2026-12-07 — [Galaxy Formation / Evolution] VESTRAL: resolved ISM, sub-parsec, star-by-star cosmological simulations of high-redshift galaxy formation — 2612.06398
2026-12-07 — [SMBHs] Extended shocks and jet$-$gas interaction in a $z\approx3.5$ radio AGN revealed by JWST/NIRSpec IFU — 2612.06448
2026-12-07 — [SMBHs] Does the Jet of M87* Precess or Wobble? — 2612.06406
2026-12-07 — [Stats] Kalman Posterior Sampling with Diffusion Priors and Simulation-Based Likelihoods — 2612.07328
2026-12-07 — [Dark Matter] Euclid Data Release (DR1). The flattening of dark matter haloes from galaxy-galaxy weak lensing — 2612.06413
2026-12-07 — [SMBHs] Ansky: Quasi-periodic eruptions in a supermassive black hole binary — 2612.07076
2026-12-07 — [SMBHs] Disentangling jet-environment connections with 400,000 radio galaxies from the LOFAR Two-Metre Sky Survey — 2612.06624
2026-12-07 — [Dark Matter] Large-scale distribution of mass versus light in DESI DR1: a luminosity-weighted clustering search for the relative distribution of baryons and dark matter — 2612.07674
2026-12-07 — [Galaxy Formation / Evolution] Starburst in Pieces at High Redshift: A Sub-kpc View of Stars, Dust, Ionized, and Molecular Gas in GN20 — 2612.06410
2026-12-07 — [Galaxy Formation / Evolution] The Magpie project: simulating the faintest satellite galaxies around the Milky Way with hydrodynamical and semi-analytical methods — 2612.06626
2026-12-08 — [SMBHs] Balmer Degeneracies and Paschen Diagnostics in Little Red Dots — 2612.08796
2026-12-08 — [SMBHs] Enhanced N/O Ratios in Little Red Dots are from Supermassive Stars — 2612.08195
2026-12-08 — [Stats] Introducing Diffsky: A Differentiable Model of the Galaxy-Halo Connection — 2612.09353
2026-12-08 — [Galaxy Formation / Evolution] CMB Secondary Measurements Rule Out Modified Cosmology for High-Redshift JWST Observations — 2612.11182
2026-12-08 — [SMBHs] Lepton Loading and Radio Loudness of Active Galactic Nucleus Jets — 2612.09452
2026-12-08 — [Stats] Subgrid Invariant Simulation Inference of Lyman Continuum Escape Utilizing Nebular Diagnostics — 2612.09128
2026-12-08 — [SMBHs] Constraining the Geometry of Little Red Dots from their Scattering-Broadened Emission Lines — 2612.09829
2026-12-08 — [Galaxy Formation / Evolution] SAGE26 Paper II: Modelling JWST observations with highly-efficient star-forming galaxies — 2612.10074
2026-12-08 — [Dark Matter] Quasinormal modes of rotating black holes in astrophysical dark-matter halos — 2612.10179
2026-12-08 — [Stats] Evidence for a relativistic dipole in galaxy clustering on linear scales — 2612.09545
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
