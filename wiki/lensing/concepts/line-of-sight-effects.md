---
title: Line-of-sight effects
type: concept
topics: [systematics, environment]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/He2021LoS.pdf
  - Strong_Lens/Despali2018LOS.pdf
  - Strong_Lens/Fleury2022LosShear.pdf
---

# Line-of-sight (LOS) effects

## TL;DR

Halos and groups along the line of sight perturb the lensing signal
beyond the leading external-convergence + shear terms. Their cumulative
effect is significant for both [[time-delay-cosmography|H0]] and
[[dark-matter-substructure|substructure inference]].

## What they are

- **Leading order** — uniform [[external-convergence-shear|κ_ext, γ_ext]].
- **Tidal / flexion terms** — produce small distortions in arcs; Fleury
  2022.
- **Discrete halos** — individual LOS halos can mimic subhaloes in the
  lens plane, and may make up a substantial share of detected perturbers.
  The ~30–50% figure is not yet checked against Despali 2018, including
  whether it is a forecast and for which redshifts and detection limit.
- **Multi-plane ray tracing** — properly accounts for non-additive
  effects; used in some cluster models
  ([[cluster-lensing|Chirivi 2017]], not yet checked).

## Why it matters for PyAutoLens

- Substructure inference must explicitly model LOS halos or marginalise
  over their abundance ([[gilman-pipeline|Gilman pipelines]], Despali
  2024).
- Time-delay cosmography requires κ_ext priors from LOS counting (see
  [[h0licow]], [[tdcosmo]]).
- PyAutoLens supports multi-plane tracers; the user must decide whether
  to use single-plane + κ_ext or full multi-plane.

## See also

- [[external-convergence-shear]]
- [[dark-matter-substructure]]
- [[time-delay-cosmography]]
- [[sources-external-shear-los]]
