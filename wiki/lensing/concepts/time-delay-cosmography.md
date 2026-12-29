---
title: Time-delay cosmography (H0 from strong lensing)
type: concept
topics: [cosmology]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Suyu2016Holicow.pdf
  - Strong_Lens/Birrer2018HolicowIX.pdf
  - Strong_Lens/Birrer2020TDCOSMOSIVH0.pdf
  - Strong_Lens/Wong2019H0licow6lenses.pdf
  - Strong_Lens/Grillo2018RefsdelHo.pdf
---

# Time-delay cosmography

## TL;DR

When a multiply-imaged variable source (typically a lensed quasar or SN)
has measured time delays Δt between images, the absolute scale of the
lens — and hence the distance to the lens and source — becomes
measurable. This anchors the [[time-delay-distance|time-delay distance]]
D_Δt ∝ 1/H0. Strong-lensing H0 is independent of the distance ladder and
the CMB, so it is an important cross-check on the
[[hubble-tension|Hubble tension]].

## What it is

For a lens with deflection ψ and time-delay distance D_Δt,

```
Δt_ij = (D_Δt / c) · [φ(θ_i, β) − φ(θ_j, β)]
φ(θ, β) = ½ (θ − β)² − ψ(θ)
```

so a measured Δt and a modelled φ give D_Δt directly. Modelling
requirements:

- A precise mass model — the dominant residual systematic.
- An accurate [[external-convergence-shear|κ_ext]] estimate.
- Lens-galaxy [[kinematics-and-lensing|stellar velocity dispersion]] (to
  limit the [[mass-sheet-degeneracy]]).
- Precise time-delay measurements (~few %).

## Programs

- [[h0licow]] — 6 lenses, ~2% H0 (Wong 2019).
- [[tdcosmo]] — successor; relaxed the power-law assumption in 2020 (Birrer
  2020), which widened the H0 error to 8–9%. Back to 3.3% by 2026 with more
  lenses and resolved kinematics.
- [[refsdal-supernova|SN Refsdal]] — first time-delay cosmography from a
  supernova (Grillo 2018, Kelly 2023).
- Forthcoming: LSST hundreds of lensed quasars, Euclid + Roman ~10⁴
  quadruple lenses.

## The H0 tension and lensing

Pre-2020 lensing-only H0 was ~73–74 km/s/Mpc, in tension with Planck
(~67.5). TDCOSMO 2020, releasing the power-law assumption, broadened the
uncertainty to 8–9% without moving the central value (74.5 +5.6/−6.1,
time-delay lenses alone). A lower value from the same paper, 67.4, needed
SLACS lenses as well and has since been withdrawn. The 2026 result, 71.1
(+2.4/−2.3), lies 1.6σ above Planck and within 1σ of the local distance
ladder ([[sources-time-delay-cosmography|TDCOSMO 2026]]). Whether the
tension is real remains open.

## Why it matters for PyAutoLens

- A PyAutoLens user measuring H0 should test **radial** freedom in the mass
  model, for example with an internal mass-sheet parameter or a composite
  profile, and use kinematics to limit it. A composite profile does not
  secure H0 by itself. How much freedom is enough is a judgement for each
  analysis.
- [[multipoles|Multipoles]] are a separate requirement. They add angular
  freedom and leave the mass-sheet freedom untouched, though missing angular
  structure can also affect the inferred slope.
- κ_ext priors must be propagated explicitly.
- Posteriors on D_Δt or H0 are end-to-end Bayesian — PyAutoFit chains
  the imaging fit, kinematics fit, and κ_ext prior together.

## See also

- [[mass-sheet-degeneracy]]
- [[external-convergence-shear]]
- [[kinematics-and-lensing]]
- [[lensed-supernovae]]
- [[h0licow]]
- [[tdcosmo]]
- [[sources-time-delay-cosmography]]
