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
has measured time delays Δt between images, the absolute scale of the lens,
and hence one combination of distances, D_Δt = (1 + z_l) D_l D_s / D_ls,
becomes measurable. This [[time-delay-distance|time-delay distance]] scales as
1/H0. The absolute scale does not rely on the distance ladder or the CMB, so
the method is an important cross-check on the [[hubble-tension|Hubble
tension]]. Turning D_Δt into H0 still needs an expansion history: the TDCOSMO
values below are for flat ΛCDM, and the 2025 and 2026 ones take Ωm from
supernovae.

## What it is

For a lens with deflection potential ψ (deflection α = ∇ψ) and time-delay
distance D_Δt,

```
Δt_ij = (D_Δt / c) · [φ(θ_i, β) − φ(θ_j, β)]
φ(θ, β) = ½ (θ − β)² − ψ(θ)
```

so a measured Δt and a modelled φ give D_Δt directly. Modelling
requirements:

- A precise mass model — the dominant residual systematic.
- An accurate [[external-convergence-shear|κ_ext]] estimate.
- An accurate PSF, reconstructed with the lens model or tested against
  alternatives. On mock JWST data, a fixed or wrong PSF biased H0 by ~14%, and
  joint modelling of source, lens and PSF cut this to ~1%
  ([[sources-time-delay-cosmography|Krizic 2026]]). The size of the error in
  published H0 values is not recorded here. For WGD 2038-4008, different
  reconstructed PSFs explained a substantial discrepancy in slope and shear
  between two codes; their delay predictions agreed within 1.2σ after
  kinematics and external convergence were included
  ([[sources-specific-lenses|Shajib 2022]]).
- Lens-galaxy [[kinematics-and-lensing|stellar velocity dispersion]] (to limit
  the [[mass-sheet-degeneracy]]). Where kinematics is the main limit on λ, a
  fractional error in σ enters H0 about twice over, because σ² and H0 both
  scale with λ at fixed distances and orbits. A velocity error shared by all
  the lenses would then not average down. The result also depends on the
  assumed stellar anisotropy.
- Precise time-delay measurements (~few %).

## Programs

- [[h0licow]] — 6 lenses, ~2% H0 (Wong 2019).
- [[tdcosmo]] — successor; relaxed the power-law assumption in 2020 (Birrer
  2020), which widened the H0 error to 8–9%. Back to 3.3% by 2026 with more
  lenses and resolved kinematics.
- [[lensed-supernovae|SN Refsdal]] — the first multiply imaged supernova
  found. Grillo 2018 (arXiv:1802.01584) shows the method. It finds 73.5
  (+4.6/−4.7) or 72.8 (+4.3/−4.1) km/s/Mpc for flat ΛCDM, depending on how the
  S2–S4 delays are measured. Both values assume a placeholder delay of 345 ±
  10 days for the last image, the errors are statistical, and the authors say
  their best estimate was still to come. Do not cite them as a measurement.
  The measurements are Kelly et al. 2023 and Grillo et al. 2024, which we have
  not read.
- Forthcoming, as the Treu 2026 review reports the forecasts
  ([[sources-time-delay-cosmography]]; the forecast papers themselves were not
  read):
  - Euclid, Rubin and Roman together should discover about 22 400 doubly and
    2300 quadruply lensed quasars (simulated sample, discoveries only). Most
    of those quads are outside Rubin's reach for measuring delays, and would
    need a dedicated space mission.
  - Ten years of LSST should give measured delays for about 800 lenses, with
    an average precision of 7%, or for 236 lensed quasars on other
    assumptions. About 90% of the LSST quasars with delays will be doubles.

## The H0 tension and lensing

Pre-2020 lensing-only H0 was ~73–74 km/s/Mpc, in tension with Planck
(~67.5). TDCOSMO 2020, releasing the power-law assumption, broadened the
uncertainty to 8–9% without moving the central value (74.5 +5.6/−6.1,
time-delay lenses alone). A lower value from the same paper, 67.4, needed
SLACS lenses as well and has since been withdrawn.

The 2026 result is 71.1 (+2.4/−2.3) for flat ΛCDM, from 11 time-delay lenses,
with Ωm from DES-Dovekie supernovae used as relative distances. It lies 1.6σ
above Planck and within 1σ of the local distance ladder. With no outside data
the same 11 lenses give 70.6 (+3.9/−3.1), for flat ΛCDM and a uniform prior on
Ωm. The authors call H0 robust to the cosmology. Their values for other
cosmologies, which need the SLACS and SL2S lenses too, are in the
[[sources-time-delay-cosmography|TDCOSMO 2026]] entry. Whether the tension is
real remains open.

## Why it matters for PyAutoLens

- A PyAutoLens user measuring H0 should test **radial** freedom in the mass
  model, for example with an internal mass-sheet parameter or a composite
  profile, and use kinematics to limit it. A composite profile does not
  secure H0 by itself. How much freedom is enough is a judgement for each
  analysis.
- [[multipoles|Multipoles]] are a separate requirement. They add angular
  freedom and leave the mass-sheet freedom untouched, though missing angular
  structure can also bias H0, by a few percent for a single lens in mock
  tests ([[multipoles]]).
- Test a fixed PSF against alternatives before trusting H0: see the modelling
  requirements above.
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
