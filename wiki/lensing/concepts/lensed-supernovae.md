---
title: Lensed supernovae
type: concept
topics: [cosmology, transients]
sources:
  - Goobar et al. 2017 — iPTF16geu
  - Grillo et al. 2018 — SN Refsdal time-delay cosmography
  - Rydberg et al. 2020 — LSST high-redshift forecasts
status: drafted
---

# Lensed supernovae

## TL;DR

Multiply-imaged supernovae are a [[time-delay-cosmography|time-delay
cosmography]] probe. The source is effectively a point. The light curve is
simpler than a quasar's but lasts only weeks to months. A good delay does not
limit the [[mass-sheet-degeneracy]]; a standardised Type Ia can limit it
through its magnification. SN Refsdal (2014, behind MACS J1149) was the first.
iPTF16geu (Goobar 2016) and several JWST-era detections have followed. Roman
is expected to find hundreds.

## What they are

- **SN Refsdal** — Type II behind a cluster member, in a cluster lens
  ([[hubble-frontier-fields|HFF]] field). The predicted-and-observed
  reappearance was a benchmark for cluster lens models. Its H0 is on
  [[time-delay-cosmography]].
- **iPTF16geu** — Type Ia at z = 0.4, lensed by a galaxy at z = 0.2,
  microlensed and ~50× magnified.
- **SN Requiem / SN H0pe / SN Encore** — JWST-era cluster-lensed
  supernovae.
- **High-z lensed SN** — Rydberg et al. 2020 predict strongly lensed SNe
  detectable to z ~ 7 in upcoming surveys.

## Why they matter

- **Delays.** The source itself has no AGN-like variability to confuse with
  microlensing. The Treu 2026 review says that one lensed supernova, the Type
  II SN Refsdal, has a delay measured to better than 2%, and that no lensed
  Type Ia has reached 2%.
- **Standard candles behind lenses.** A standardised Type Ia can limit the
  [[mass-sheet-degeneracy]] through its magnification. This was done for SN
  H0pe by weighting lens models, which the review says is not a complete
  treatment. Microlensing, millilensing and dust can bias the brightness, by
  less than the present statistical errors.
- **H0 so far.** The review gives SN Encore as 66.9 (+11.2/−8.1) km/s/Mpc, and
  69.2 (+9.6/−8.0) from a second analysis. It says that the lensed-supernova
  values so far do not fully account for the mass-sheet degeneracy or the line
  of sight, so their errors are not directly comparable with TDCOSMO's
  ([[sources-time-delay-cosmography|Treu 2026]]).
- **In a cluster lens** the mass model enters H0 too: see the time-delay
  anchors on [[cluster-lensing]].
- Sample size in LSST/Roman era → competitive H0.

## Why it matters for PyAutoLens

PyAutoLens supports time-varying sources in the forward model. Users
modelling cluster-lensed SNe combine imaging + time delays + source
spectroscopy in the same hierarchical inference. Cluster lensing models
require dozens of mass components; pipelines like SLaM scale poorly here
— see [[cluster-lensing]].

## See also

- [[time-delay-cosmography]]
- [[cluster-lensing]]
- [[hubble-frontier-fields]]
- [[sources-lensed-supernovae]]
