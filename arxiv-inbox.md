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
last digest: 2026-12-15
2026-12-09 — Axion Strings from Strong-Lens Polarimetry — 2612.11894
2026-12-09 — Prospects of Detection of Strongly Lensed Gravitational Wave Sources with International Gravitational Wave Observatory Network of Five Detectors — 2612.12498
2026-12-09 — Spectroscopic redshifts of selected flat-spectrum radio sources II — 2612.12746
2026-12-09 — RIOJA. A clumpy, dust-rich merger at $z=7.13$: JWST and ALMA characterization of A1689-zD1 — 2612.11936
2026-12-10 — Cosmological-Model-Independent $H_0$ from GWTC-5.0 Standard Sirens, Unanchored Type Ia Supernovae, and TDCOSMO Time-Delay Lenses — 2612.15168
2026-12-11 — Explaining dense perturbers in strong lensing with a small-scale-enhanced primordial power spectrum — 2612.16183
2026-12-11 — Lensing Anomalies from Wave Dark Matter in Galaxy Clusters — 2612.15665
2026-12-14 — The QUBRICS Collection of the most luminous quasars at $2.5<z\leq5$ — 2612.18884
2026-12-15 — Probing Dark Matter Substructure with Time-Delay Anomalies in Lensed FRBs — 2612.20072
2026-12-15 — A JWST-updated strong-lensing model of MACS J1206.2-0847: extended surface-brightness constraints from the Snake arc — 2612.19835
