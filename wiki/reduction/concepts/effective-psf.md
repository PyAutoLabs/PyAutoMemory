---
title: The effective PSF
type: concept
topics: [psf, epsf, undersampling]
sources:
  - Anderson & King 2000
  - Millon et al. 2024
status: drafted
---

# The effective PSF

## TL;DR

The effective PSF (ePSF) is the PSF as the pixels record it. One star in an undersampled image does not show its shape,
so it is built from many stars at different positions within a pixel. Library ePSFs exist for HST, but they describe
exposures that have not been resampled, not drizzled mosaics.

## What it is

Each star samples the ePSF at a few points. Stars at other sub-pixel positions fill in the gaps, giving a model on a grid
finer than the detector's pixels.

## Why it matters

The PSF is a main source of error in fits to bright, compact light. The right route depends on the data: a library
PSF for exposures with few stars, a PSF from field stars when there are enough bright ones, and for adaptive optics
often a PSF from separate star observations or from the lens itself.

## Key results from the literature

- A poor PSF in undersampled data gives systematic errors in star positions
  ([[sources-point-spread-functions#anderson-king-2000-the-effective-psf]]).
- The ACS/WFC library PSFs are for calibrated `flt` images. Focus changes alter the core by up to 5%, and
  focus-dependent models beat the static library ([[sources-point-spread-functions]]).
- In a simulated test with six very bright stars, STARRED recovered the PSF better than PSFr and photutils. The test did
  not use drizzled data ([[sources-point-spread-functions#millon-et-al-2024-the-starred-method-and-tests]]).
- Keck adaptive-optics PSFs change quickly, so several PSF stars should be compared ([[sources-keck-adaptive-optics]]).

## See also

- [[undersampling-and-drizzling]]
