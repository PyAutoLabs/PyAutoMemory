---
title: External convergence and shear
type: concept
topics: [systematics, environment]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Wong2011ShearEnvironment.pdf
  - Strong_Lens/Birrer2019ShearWLSL.pdf
  - Strong_Lens/Fleury2022LosShear.pdf
  - Strong_Lens/Chirivi2017_Lineofsight_Clusters.pdf
---

# External convergence and shear

## TL;DR

The mass between the observer and the source — and **not** in the lens
galaxy — perturbs the lensing signal. A constant sheet adds external
convergence κ_ext (rescales the mass-sheet, see
[[mass-sheet-degeneracy]]). A tidal field adds external shear γ_ext.
Both are mandatory in any high-precision lens model.

## What it is

- κ_ext is estimated by counting galaxies along the LOS to the lens
  (Suyu / Rusu method) and calibrating against ray-traced cosmological
  simulations like Millennium.
- γ_ext is fit directly from the image as a two-parameter constant shear,
  but is partially degenerate with lens ellipticity (see
  [[shear-ellipticity-degeneracy]]).
- LOS halos beyond the leading-order κ_ext, γ_ext add higher-order
  perturbations (flexion-like terms; Fleury 2022; Birrer 2019; Chirivi 2017
  for clusters).

## Why it matters

- H0 from time delays scales with (1 − κ_ext). Mis-estimating κ_ext by
  Δκ propagates linearly to ΔH0/H0 = -Δκ.
- LOS halos contribute to apparent [[dark-matter-substructure|substructure
  signal]] at the ~10–50% level (Despali 2018, He 2021).
- [[lens-statistics|Population statistics]] inherit a bias if LOS effects
  are not modelled.

## Our simulations: surroundings do not explain the SLACS shears

In 1,000 simulated sightlines with halos, galaxies and the lens's
surroundings, at lens redshift 0.2 and source redshift 0.6, a power law plus
shear fit gives a mean shear of 0.020 (0.019 for a lens of axis ratio 0.7).
Published SLACS samples have larger means, except Shajib 2021 for satellites.
Fitted shears of 0.04 or more lie within 30 degrees of the mass axis 40% of
the time at axis ratio 0.88 and 43% at 0.7. Chance is 33%, and 74-80% is
observed. A separate maximal case, with lenses in overdensities, gives a mean
of 4% against 8.5% for SLACS; the log does not give its redshifts. In this
model the surroundings and line of sight do not explain the large, aligned
shears fitted to SLACS lenses. At lens redshift 0.5 and source redshift 1.0
the mean is 0.041; alignment there is not recorded.

The simulations did not show what supplies the rest. Related paper:
[[sources-bulge-halo#etherington-2023-shear]].

**Revisit if:** The environment model, the satellite survival fraction or the
observed SLACS shears change, or refits of SLACS lenses give smaller shears.

**Records:**
- [galaxy_sightlines](https://github.com/PyAutoLabs/PyAutoCortex/blob/main/projects/galaxy_sightlines.md)

## See also

- [[mass-sheet-degeneracy]]
- [[time-delay-cosmography]]
- [[line-of-sight-effects]]
- [[shear-ellipticity-degeneracy]]
- [[sources-external-shear-los]]
