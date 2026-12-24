# arXiv inbox

Papers the nightly arXiv digest suggested, waiting for a decision. Nothing here
is in the reading queue yet — the inbox is the tier *in front of* it.

Format:

- One paper per line: `<YYYY-MM-DD> — <title>`, optionally followed by
  ` — <arXiv id or URL>` (same title/ref convention as `reading-queue.md`).
- The date is the arXiv **announcement** date the digest ran against, and is
  the expiry anchor — not the day the paper was submitted.
- The Dashboard renders each line with a 📄 button straight to the paper's PDF
  (the ref above is what makes it possible) plus four one-tap actions: ➕ add to
  the reading queue, 📥 intake into memory, 📑 make citeable, ✖️ dismiss.
- Un-acted lines **lapse after 7 days** (`INBOX_WINDOW_DAYS` in
  `scripts/inbox_actions.py`) and are swept by the nightly job. A swept line is
  not lost: git history holds it. This is deliberate — the never-delete rule in
  `reading-queue.md` protects *reading history*, and an un-acted suggestion is
  not history.
- One `last digest: <YYYY-MM-DD>` line, directly below the `---`, records the
  last run of the nightly digest — **papers or none**. It is what lets an empty
  inbox say *which* kind of empty it is: dated today it is a genuinely quiet
  day, four days stale it means the filing is broken and papers were lost. The
  same job the `#papers` empty-day heartbeat does on the Slack side. It is
  replaced, never accumulated, so the sweep has nothing to age out.
- Written by PyAutoMind's `arxiv_papers.yml`. Hand edits are safe but will race
  a nightly run; prefer the Dashboard buttons.

---
last digest: 2026-12-24
2026-12-18 — A first look at galaxy-scale strong lenses with Roman — 2612.29317
2026-12-18 — Dual AGN Candidate in the Host of the Wide-Separation Lensed Quasar SDSS J1326+4806 — 2612.28514
2026-12-21 — A practical approach to power-law elliptical multipole perturbations in strong gravitational lensing — 2612.31250
2026-12-22 — Discovery of a compact 12,000 solar mass perturber in a quasar lens — 2612.31505
2026-12-22 — Galaxy-scale strong-lens candidates in Roman commissioning imaging — 2612.33956
2026-12-23 — An ultramassive black hole 7.1 Gyr ago in the first Einstein spiral gravitational lens — 2612.37694
2026-12-23 — Extreme Cusp Lensing Anomalies as Probes of Dense Dark Matter Subhalos — 2612.36317
2026-12-23 — Breaking the Mass-Sheet Degeneracy with Gaia Quasar Variability — 2612.35703
2026-12-23 — The First ALMA Survey of the 380 GHz H2O Line in High-redshift Strongly Lensed HyLIRGs:1 Evidence for Maser Emission — 2612.36243
2026-12-24 — Strongly Lensed Images in Galaxy Clusters from Euclid DR1: A Gold Sample for High-Precision Lens Modelling — 2612.39596
2026-12-24 — Quantum Machine Learning for Strong Gravitational Lens Finding: A Study of Image Encodings — 2612.39224
2026-12-24 — IceCube candidate neutrino emitter PKS 1413+135 is gravitationally lensed on pc-scales — 2612.39185
2026-12-24 — Testing general relativity inside massive galaxies with resolved stellar kinematics and the first Euclid strong lenses — 2612.38368
