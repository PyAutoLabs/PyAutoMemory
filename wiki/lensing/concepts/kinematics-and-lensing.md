---
title: Joint lensing + kinematics
type: concept
topics: [methods, galaxy-structure]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Gebhardt2011M87GeminiIFIS.pdf
  - Strong_Lens/Smith2017_StellarDyn_IMF.pdf
  - Strong_Lens/Cao2021MangaLenses.pdf
---

# Joint lensing + kinematics

## TL;DR

The same potential that lenses light also confines stars. Combining
lensing constraints (mass within θ_E, angular structure) with stellar
kinematics (radial profile of σ) limits the
[[mass-sheet-degeneracy]] and the [[radial-angular-degeneracy]], and so
constrains the radial mass profile. How well depends on the velocity errors,
and on what is assumed about stellar orbits and the lens's shape in depth.

## What it is

- Long-slit or IFU spectroscopy of the lens galaxy → spatially-resolved
  σ(R).
- Forward-model σ(R) under a chosen anisotropy parameterisation (Jeans /
  Schwarzschild).
- Joint Bayesian inference over the lens + dynamical model
  ([[pyautofit]] supports this via shared parameters).

## Why it matters

- **H0 cosmography** — kinematics is TDCOSMO's primary route to limiting
  the [[mass-sheet-degeneracy]] ([[tdcosmo]]). The quality of the velocity
  data matters: SDSS dispersions of SLACS lenses had underestimated errors
  ([[sources-kinematics|Knabel 2024]]), and resolved JWST maps now exist for
  several time-delay lenses ([[sources-kinematics|Knabel 2026]]).
- **GR tests** — the lensing/dynamics ratio probes γ_PPN
  ([[gr-tests|Collett 2018]]).
- **IMF / dark matter** — bulge-halo decomposition gains a second
  independent constraint on M(R).

## Datasets

- SDSS / MaNGA velocity dispersions for SLACS lenses (Cao 2021, Smith
  2017).
- IFU spectroscopy of TDCOSMO lenses (Birrer 2020 and follow-ups).
- ETG kinematics literature (ETGKine1, ETGKine2 — not currently in
  scope).

## See also

- [[bulge-halo-decomposition]]
- [[mass-sheet-degeneracy]]
- [[time-delay-cosmography]]
- [[gr-tests]]
- [[sources-kinematics]]
