---
title: Lens finding in wide-field surveys
type: concept
topics: [surveys, methods]
sources:
  - Metcalf et al. 2018 — lens finding challenge
  - Jacobs et al. 2019 — strong lensing DES
  - Jaelani et al. 2023 — strong lensing find HSC
  - Rojas et al. 2022 — DES lens model finding
  - Holloway et al. 2024 — Bayesian lens finding
  - Gavazzi et al. 2014 — Ringfinder
  - Sonnenfeld et al. 2018 — Yattalens
  - Sonnenfeld et al. 2020 — HSC lens modelling find
  - Collett 2015 — lens forecasts for DES, LSST and Euclid
  - Jacobs et al. 2017 — networks and volunteers in CFHTLS
  - Tran et al. 2022 — AGEL spectroscopy of network-found candidates
  - Euclid Collaboration 2026 — DR1 catalogue and discovery pipeline
status: drafted
---

# Lens finding

## TL;DR

How many lenses a survey can find depends on its depth, sharpness and area, and on how the
search is done: Collett 2015 forecasts 170000 in Euclid and 39000 in LSST (15000 and 20000
deg², stacked images). Neural networks
(Jacobs 2019, Rojas 2022) are now the standard way to rank a pre-selected catalogue.
Candidates are ranked by the network and then graded by experts, whose grades are subjective
([[sources-lens-finding|EuclidDR1EclipseB]]). A candidate is not a confirmed lens.
Citizen-science projects such as Space Warps provide classifications and validation samples.

## What it is

- **Ringfinder** (Gavazzi 2014) — uses two-band difference imaging to detect blue
  residuals around smooth red foreground galaxies. It therefore favours blue sources
  around red galaxies.
- **YattaLens** (Sonnenfeld 2018) — arc detection followed by lens-model fitting.
- **CNN lens finders** — Jacobs et al., Petrillo et al.,
  Schaefer, Rojas 2022; standard for DES, KiDS, HSC.
- **Calibrated classifier ensembles** (Holloway 2024) — combine citizen-science and
  neural-network scores into probabilities suitable for candidate ranking.
- **Citizen science** — Space Warps for HFF and CFHT-LS; people may still do better on
  rare morphologies, but we have found no measurement of both on rare types (see below).

## How many lenses

Collett 2015 forecasts these discoverable galaxy-galaxy lenses, assuming the lens galaxy can
be subtracted down to Poisson noise:

| Search | Euclid (15000 deg²) | LSST (20000 deg²) | DES (5000 deg²) |
|---|---|---|---|
| Ordinary stacked images | 170000 | 39000 | 1400 |
| Every stack of the sharpest exposures, each searched | — | 120000 | 2400 |
| The same stacks, with g − i difference imaging | — | 62000 | 1300 |

Euclid DR1 (2000 deg²) reports 6073 grade A candidates. The search is estimated to have
found 0.81 (+0.09/−0.17) of those it could have found, which suggests about 7500, not
counting lenses removed by the catalogue selection (EuclidDR1EclipseB).

## Networks rank, people vet

- **Why people are needed.** High-confidence candidates are only about 1 in 4500 of the
  objects searched in Euclid DR1 (EuclidDR1EclipseA). Of the top 1000 from one Euclid Q1
  network, 163 were grade A or B (EuclidCollaboration2025a).
- **Completeness.** The main DR1 search found 0.73 of grade A lenses and 0.34 of grade A+B
  (EuclidDR1EclipseB). That is the whole search, volunteers and experts included, not the
  networks alone. The 0.81 above is for grade A over the full DR1 area.
- **Spectroscopy.** One follow-up of network-found, visually inspected candidates in DES and
  DECaLS targeted 79 of about 1900, with Einstein radii of about 1 arcsec or more, giving
  priority to those with a known lens redshift. Of the 77 with a measured redshift, 53 had
  secure redshifts for both lens and source, 15 for only one of them, 5 were inconclusive
  and 4 were not lenses (Tran 2022). The authors quote a success rate of at least 88%
  (68/77), which counts the systems with one redshift. They give no rate by grade, and the
  rate need not hold for candidates that were not targeted.

**People and networks on rare types:**

- In CFHTLS, networks trained on simulated lenses recovered 22 of 59 candidates that
  volunteers had found and earlier searches had missed. Those missed by the networks included
  cluster-scale lenses, red sources and possible edge-on spiral deflectors, which were not in
  the training set. The test cannot show what the volunteers missed (Jacobs 2017).
- In the main Euclid DR1 search the volunteers mostly saw objects that the networks had
  already ranked highly, so it does not compare the two. From the counts in its Table E.1 we
  work out that about 20% of the grade A candidates found, and about 41% of grade A+B,
  reached the experts only through volunteers. The paper estimates that the volunteer stages
  passed on about half of the grade A lenses left to them. It gives no split by lens type
  (EuclidDR1EclipseB).

## Why it matters

- For science with samples of 100+ lenses, the finder is one part of the **selection
  function**. Which galaxies act as lenses, the parent-catalogue cuts, the finder, the human
  grading and any spectroscopic follow-up all shape the sample, each acting on what the
  previous step passed (see [[selection-effects]]). In Euclid DR1, 68 million of roughly
  900 million sources reached the networks (EuclidDR1EclipseA); we have no record of how
  many lenses the cut removed.
- Robust statistical inference (e.g. [[lens-statistics|Sonnenfeld statistics series]])
  requires a calibrated selection function. Two things are called calibrated, and the first
  does not supply the second:
  - A calibrated **score** is the probability that a candidate is a lens. It gives the
    expected purity of a list, provided the list resembles the calibration sample.
  - A calibrated **selection function** is the probability that a lens of given Einstein
    radius, redshift and source brightness ends up in the sample. It is often measured by
    recovering simulated lenses, and is then only as realistic as those simulations.
- For [[euclid-q1]] and Roman / LSST, the lens-finding pipeline is part
  of the science pipeline, not a pre-processing step.

## Why it matters for PyAutoLens

PyAutoLens can be used downstream of a finder to model candidates in batch. The finder's
selection function is an input to any population study built on the PyAutoLens models.

## See also

- [[selection-effects]]
- [[lens-statistics]]
- [[deep-learning-lensing]]
- [[euclid-q1]]
- [[space-warps]]
- [[sources-lens-finding]]
