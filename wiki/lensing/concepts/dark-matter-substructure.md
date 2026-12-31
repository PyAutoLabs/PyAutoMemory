---
title: Dark matter substructure from strong lensing
type: concept
topics: [dark-matter]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Vegetti2018StellarNeutrinos.pdf
  - Strong_Lens/Nightingale2022Scanm.pdf
  - Strong_Lens/Despali2022Sensitivity.pdf
  - Strong_Lens/Despali2024SensitivityII.pdf
  - Strong_Lens/Gilman2019ConstraintsDM.pdf
---

# Dark matter substructure

## TL;DR

The CDM paradigm predicts a population of low-mass subhaloes inside
galaxy haloes that are largely invisible electromagnetically. Strong
lensing detects them via two principal techniques:

1. **[[gravitational-imaging]]** — the perturber distorts an extended arc;
   modelled directly. (Vegetti, Koopmans, Nightingale, He, Minor lines of
   work.)
2. **[[flux-ratio-anomalies]]** — the perturber alters image fluxes in a
   multiply-imaged QSO; statistical inference over the population.
   (Mao & Schneider, Dalal & Kochanek, Gilman.)

PyAutoLens implements (1); (2) is typically done with separate tooling.

## What it is

In CDM, subhaloes follow a steep mass function dN/dM ∝ M⁻¹·⁹ above
~10⁶ M_⊙. Warm or self-interacting DM ([[dark-matter-physics]]) cuts the
mass function or modifies inner densities.

The observable in extended-arc systems is the **change in arc surface
brightness** caused by the subhalo's extra deflection, to first order the
source brightness gradient times that deflection. Only the part that the
smooth lens model and the source cannot absorb counts as a detection. The
detection threshold is set by data noise, source contrast, and mass-model
flexibility.

## Sensitivity and biases

- Despali 2018 / 2022 / 2024 calibrate sensitivity vs. mass, position,
  and image properties.
- Maresca 2021 warns that "unphysical" pseudo-Jaffe perturbers are
  preferred over NFW by lens data, suggesting a flexibility bias.
- LOS halos (not in the lens plane) may contribute substantially, by a
  share not yet checked ([[line-of-sight-effects]]; Despali 2018; He 2021).
- Mass-sheet-style degeneracies between subhalo profile and the smooth
  mass model are partially broken by spatial gradient information
  (Minor 2020 / 2021 on dark concentration).
- [[multipoles|Angular multipoles]] absorb part of what would otherwise
  be interpreted as substructure (Cohen 2024, Amvrosiadis 2025, Stacey
  2024).

## State of the art

**Individual detections.** Three are listed, here and on [[gravitational-imaging]]. None
is yet confirmed from the paper it is credited to:

- SDSSJ0946+1006 ("the Jackpot"; credited to Vegetti 2010 and Minor 2021) — *unverified*.
- JVAS B1938+666 (credited to Vegetti 2012) — *unverified*.
- SDSSJ1430 (credited to Powell 2020) — *unverified*, and doubtful: that paper tests a
  modelling method on mock data and reports no detection.

**Warm dark matter.** The lensing bound we can show comes from flux ratios of 31 JWST
quasars: thermal relic mass above 5.6 or 6.4 keV depending on the subhalo prior, at Bayes
factor 10:1 ([[sources-flux-ratios|Keeley 2025]]). Vegetti 2018, Ritondale 2018 and Enzi
2020 are earlier constraints; we have not yet checked them for a number.

**Self-interacting dark matter.** Flux ratios of 29 JWST quads prefer models with
core-collapsed SIDM haloes over CDM ([[sources-flux-ratios|Gilman 2026]]):

- The Bayes factors are 8:1 to 24:1, measured against the best-fitting SIDM model. They
  depend on the assumed subhalo abundance and collapsed-halo profile.
- This is below 3σ on the calibration the authors use; 54 simulated CDM surveys gave at
  most 3:1. They ask for independent confirmation.
- Within CDM the data need 5–10 times the expected globular-cluster surface density. The
  paper's summary says more subhaloes than predicted are needed as well, while its caveats
  say globular clusters alone would do.

**Mass-function cutoff.** A turnover in the mass function is limited to half-mode masses
below 10^7.6–10^7.8 M_⊙ at 10:1 odds, depending on the subhalo prior (Keeley 2025).

**Robust mass.** For smooth, spherical profiles that fit the data well, a perturber's
projected mass inside its robust radius hardly depends on the profile assumed. Report that
mass and radius beside M and c: see [[dark-matter-physics]].

**Forecasts.**

- Forecasts for [[euclid-q1|Euclid]] / Roman / SKA show 10⁴-class samples
  → high-precision DM constraints.

## Why it matters for PyAutoLens

- PyAutoLens is one of the principal codes used for the gravitational-
  imaging detection problem ([[sources-dark-matter-substructure|Nightingale 2022, Etherington]]
  series).
- The pipeline must: include sufficient angular complexity, treat LOS
  halos, control source-regularisation systematics, and report Bayes
  factors against a "no subhalo" model.

## See also

- [[gravitational-imaging]]
- [[flux-ratio-anomalies]]
- [[multipoles]]
- [[dark-matter-physics]]
- [[line-of-sight-effects]]
- [[sources-dark-matter-substructure]]
