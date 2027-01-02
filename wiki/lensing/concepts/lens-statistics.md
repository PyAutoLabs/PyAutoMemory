---
title: Lens population statistics
type: concept
topics: [populations]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Sonnenfeld2021StatsI.pdf
  - Strong_Lens/Sonnenfeld2021StatsII.pdf
  - Strong_Lens/Sonnenfeld2022Stats.pdf
  - Strong_Lens/Li2023StrongLensPopulations.pdf
  - Strong_Lens/Geng2025SLRelations.pdf
---

# Lens statistics

## TL;DR

Large samples make strong lensing a **population science**: it studies scaling
relations between σ, M_*, M_E, redshift, dark-matter fraction and so on. HSC
and DES gave the earlier samples. Euclid DR1 already gives 15 072 graded
candidates over 2000 deg² (6073 grade A; `EuclidDR1EclipseA`,
[[sources-lens-finding]]). About 10⁵ are forecast for the full Euclid survey,
and LSST is still to come. These are graded candidates; we have not checked
how many are confirmed: the DR1 catalogue paper (arXiv:2611.15883) has not
been read for this.

Scaling relations can constrain galaxy evolution if the distances are known,
from an assumed cosmology or from other measurements. They can constrain
cosmology only if the evolution of the lens galaxies is modelled as well and,
where stellar velocity dispersions are used, their ratio to the lensing value.
The two population-level cosmology studies filed under this topic are tests on
simulations (`Holloway2026`, [[sources-gr-cosmology]]; `Jarugula2026`,
[[sources-deep-learning-lensing]]).

## What it is

Population-level inference treats each lens as a noisy realisation of a
hierarchical model:

- Hyperparameters describing the joint distribution of lens properties.
- Per-lens parameters, whose prior is the population distribution at given
  hyperparameters. If lenses are first fitted separately, divide out the prior
  used in those fits before combining them.
- Marginalise per-lens parameters; constrain hyperparameters from the
  ensemble.
- Include the probability that a lens enters the sample. Put it inside each
  lens's integral over its properties, and divide by the fraction of the
  modelled population that would have entered the sample, which depends on the
  hyperparameters. The factor inside the integral can be left out if the
  selection is a rule applied to the same data that are fitted.

Without the last step the result describes the detected lenses, not the parent
galaxies, and the bias does not shrink as the sample grows. The step is not
needed if the model is conditional on every property that selection depends
on. Candidate samples also need a term for objects that are not lenses. See
[[selection-effects]], and the calibrated selection function on
[[lens-finding]].

**Statistical strong lensing** is a series on this method
([[sources-lens-statistics]]). Part III (arXiv:2109.13246) gives a formalism
for a lens sample with a known selection function and tests it on simulated
data: 10⁵ galaxies, of which 867 are lenses. It does not analyse real HSC
lenses. We have not checked which data parts I and II use. Sonnenfeld 2023,
*Strong lensing selection effects*, is a separate paper that simulates
Euclid-like surveys ([[sources-selection-effects]]).

## What a large sample can and cannot measure

One lens with only an Einstein radius gives neither its mass slope nor the
split between stars and dark matter. These need one of:

- a slope constrained by the lensed images;
- stellar dynamics;
- a population model that assumes similar galaxies share a profile and uses
  their range of Einstein radii relative to galaxy size.

Einstein masses also need source redshifts.

The Euclid DR1 catalogues record photometric redshifts and stellar masses of
the lens galaxies for 9538 systems (`EuclidDR1EclipseD`), and lens models
judged successful for 67.5% of grade A and 43.1% of grade B
(`EuclidDR1EclipseC`, [[sources-pyautolens-papers]]). The models fix an
isothermal profile and the stellar masses assume a Salpeter IMF, so the slopes
and dark-matter fractions implied by these catalogues depend on those choices.

## Why it matters

- **Does the mass slope change with redshift, mass or σ? Not settled.**
  - Geng 2025 finds dγ/dz = −0.20 ± 0.12 from 132 lenses (of a compilation of
    161), using lensing and velocity dispersions with spherical power laws and
    no selection model. Its fits to binned data give steeper values, −0.32 ±
    0.10 and −0.40 ± 0.07. It also finds that γ rises with velocity
    dispersion, by 0.59 ± 0.13 per factor of ten in σ, and notes that earlier
    studies disagree on this.
  - Jiang 2026 uses 200 lenses, including that same compilation, and models
    the part of selection that depends on lens-galaxy brightness. It finds γ =
    2.00 (+0.07/−0.15) at z < 0.5 and 1.81 (+0.17/−0.21) at 0.6 < z < 1.0 (31
    lenses), a difference of about 1σ that the authors call suggestive.
    Including selection hardly changes these values. In an exploratory run
    where the velocity dispersion function is also left free, the
    high-redshift value is 1.96 (+0.22/−0.31) with selection and 1.67
    (+0.22/−0.12) without.
  - Other methods disagree, as these two papers report them: two lensing-only
    studies prefer a positive trend, one of them for the same lenses that show
    almost no trend with dynamics, and dynamics-only studies find either no
    trend or −0.20 ± 0.03.
- Stellar IMF / dark-matter-fraction trends with M_*.
- Selection-function corrections (see [[selection-effects]]).

## Why it matters for PyAutoLens

PyAutoFit supports hierarchical inference: per-lens PyAutoLens fits are
chained into a top-level hyperparameter inference.

## See also

- [[selection-effects]]
- [[lens-finding]]
- [[sources-lens-statistics]]
