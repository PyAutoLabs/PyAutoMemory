---
title: Cluster-scale strong lensing
type: concept
topics: [cluster-lensing]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - StrongLensCluster/Richard2017HFFModels.pdf
  - StrongLensCluster/Atek2015HFFUV.pdf
  - StrongLensCluster/Jullo2008CosmologicalConstraints.pdf
  - Strong_Lens/Chirivi2017_Lineofsight_Clusters.pdf
  - Strong_Lens/Schneider2013SPT.pdf
---

# Cluster-scale strong lensing

## TL;DR

Clusters produce many multiple-image systems from background galaxies at
different redshifts. In the parametric approach, a single mass model —
typically NFW or elliptical-NFW for the smooth dark matter halo plus dozens to
hundreds of parametric profiles for member galaxies — is jointly fit to all
the constraints. The deliverable is the cluster mass map and the magnification
at every position behind it. Both depend on the model, and high magnifications
depend on it strongly.

## How far models agree

- **Mass.** In the six Hubble Frontier Fields clusters, the mass inside a
  circle of 1 arcmin mostly scatters by less than 5% between models (version
  4, five to eight teams per cluster), though by 20% in MACS J1149, where two
  models from one team differ. This is a circular average and does not show
  that the mass maps agree point by point.
- **Magnification** at a given position agrees much less well: where one model
  gives 3, the others scatter by about 40%, and where it gives 10, by about
  65% (45% to 82% depending on the cluster). That is 4 to 6 times the
  statistical error of a single model. The others also tend to be lower: their
  median is about 8 where one model gives 10 ([[sources-cluster-lensing|Raney
  2020]]).
- This measures agreement between models, not error against the truth. We hold
  no such figure for magnifications near 100.
- Williams 2026 attributes differences between mass maps below about 30 kpc to
  shape degeneracies, and argues that the [[mass-sheet-degeneracy]] is not the
  cause ([[sources-degeneracies-systematics]]).

Compare several models before using a high magnification.

## What it is

In the parametric approach:

- **Smooth halo(s)** — one or more NFW or PIEMD profiles for the
  cluster-scale DM.
- **Cluster members** — hundreds of small Pseudo-Jaffe / PIEMD profiles
  tied to the galaxies' luminosities via a scaling relation.
- **External + LOS structure** — used in some cluster models
  ([[line-of-sight-effects]]; Chirivi 2017, not yet checked). The size of the
  effect is not recorded here.
- **Time-delay anchors** — when a lensed SN ([[lensed-supernovae|Refsdal]]) or
  quasar is present. A single measured delay constrains H0 if the mass model
  is known, or the mass model if H0 is assumed. Ratios of several delays from
  one source test the mass model without H0. Shape degeneracies shift time
  delays by ~1%, up to ~10% for some sources, in MACS J0416 (Williams 2026);
  at a fixed observed delay, H0 shifts by the same fraction.

Many models fit image positions only; modelling the extended light of a source
tightened the mass constraints in one cluster
([[sources-lens-modeling-methods|Acebron 2024]]). Free-form models do not tie
the mass to set halo profiles. Hybrid models leave the large-scale haloes free
but keep set density profiles for the small-scale ones (both as defined in
Raney 2020).

## Why it matters

- **High-z science** — clusters magnify galaxies at z > 6, by factors above 10
  near critical curves (range not yet checked against Atek 2015;
  [[hubble-frontier-fields]]). This is said to let JWST observe otherwise
  undetectable sources; that statement still needs a JWST-era source.
- **Cosmography** — ratios of distances to sources at different redshifts
  depend on Ω_m and w but not on H0. For one source the distance ratio is
  degenerate with the lens potential. Sources at several redshifts strongly
  reduce this, but Ω_m stays partly degenerate with the cluster mass
  distribution, so results rest on the mass model.
  - Caminha 2022 ([[sources-cluster-lensing]]) combines five clusters chosen
    for their regular shape, each with 7 to 20 sources that have spectroscopic
    redshifts over a wide range, and fits parametric pseudo-isothermal haloes.
    For a flat universe with constant w it finds, from lensing alone, Ω_m =
    0.30 (+0.09/−0.11) and w = −1.12 (+0.17/−0.32), at 68%. Single clusters
    constrain both only weakly, apart from Abell S1063.
  - The authors leave out merging clusters, partly because simple parametric
    models of them might bias the result. They also tried NFW haloes, which
    fit less well, but do not say how the cosmological values change.
  - The earlier citation "Jullo 2008" is probably Jullo et al. 2010 (Science
    329, 924; Abell 1689); not yet read, confirm before changing.
- **DM physics** — five different tests of self-interacting dark matter
  ([[dark-matter-physics]]):
  - Core sizes: limits are published, but none has been read, so no value is
    given yet.
  - Mass-to-gas offset ([[sources-cluster-lensing|Rihtaršič 2026]]).
  - Mass-to-galaxy offset: a weak test. Simulations give small offsets even
    when dark matter self-interacts, so no offset does not necessarily mean no
    self-interaction (argued in Jee 2026, who propose a rival method).
  - Separation of merging haloes: eleven clusters with double radio relics,
    combined, give a cross-section per unit mass below 0.22 cm² g⁻¹ at 68% and
    0.63 at 95% ([[sources-cluster-lensing|Jee 2026]]). Without the most
    informative cluster these rise to 0.38 and 0.95. This is an effective
    limit for contact scattering at the speeds of cluster mergers, so it must
    not be applied to small haloes, where the speeds are lower. It is recent
    and we hold no independent test of it.
  - Subhaloes traced by lensed stars ([[sources-dark-matter-physics|Li 2026]];
    qualitative, 10⁶–10⁸ M_⊙ only). It assumes a cross-section that depends on
    velocity, so its value must not be applied to the cluster halo.
- **Galaxy-scale lensing excess in clusters** ([[sources-cluster-lensing|Roche
  2026]]) — not a clean dark-matter test: baryons raise it by up to 10 times,
  and the remaining tension depends on the field of view.

## Codes

- LENSTOOL (Jullo / Kneib).
- glafic (Oguri).
- MARS ([[sources-cluster-lensing|Cha & Jee 2022]]): free-form. The mass is a
  grid with maximum-entropy regularisation, without assuming that light traces
  mass. On two simulated clusters the authors find it on a par overall with
  the best light-traces-mass methods and closer to the true radial mass
  profile (within about 1%), but worse at galaxy-scale substructure and, in
  one of the two, at magnification.
- Light-traces-mass approaches. Usage varies: Cha & Jee use this name for
  parametric models in general. Some methods mix the ideas: one Frontier
  Fields team uses a free-form method whose galaxies start with mass set by
  their light and are then optimised.
- PyAutoLens supports cluster-scale modelling but is more commonly used
  at galaxy scale.

## Lesson: Lenstool's local image search misses unobserved images

Lenstool's way of finding images, a local search near each observed image,
cannot find images the model predicts but nobody observed. In one trial with a
JAX port those images carried about 75% of the image-plane chi-squared away
from a good model. A fit using it needs another check for extra images.

The 75% comes from one trial, and its record does not name the model or data
set.

**Revisit if:** The local search is combined with a count of images over the
whole field.

**Records:**
- [cluster-shared-family-tracing](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/cluster-shared-family-tracing.md)

## See also

- [[hubble-frontier-fields]]
- [[lensed-supernovae]]
- [[line-of-sight-effects]]
- [[lensed-source-science]]
- [[sources-cluster-lensing]]
