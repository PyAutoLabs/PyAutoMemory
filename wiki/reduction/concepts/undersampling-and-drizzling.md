---
title: Undersampling and drizzling
type: concept
topics: [drizzle, undersampling, pixel-scale]
sources:
  - Fruchter & Hook 2002
  - Rhodes et al. 2007
  - Anderson 2016
status: drafted
---

# Undersampling and drizzling

## TL;DR

Drizzling combines dithered exposures onto one finer grid. It works well for faint, partly resolved sources. When
the detector's pixels are large compared with the PSF, resampling changes the shape of sharp features by an amount
that depends on where they fall in a pixel. No drizzle setting fully removes that, so for badly undersampled data it
can be better to model the individual exposures.

## What it is

An image is undersampled when there are fewer than about two pixels across the PSF. Drizzle shrinks each input pixel
by `pixfrac`, drops it onto an output grid, and adds up the overlaps using weights. It conserves flux and removes
distortion. The price is that every output pixel is a mixture of input pixels.

## Why it matters

A lens model predicts the image pixel by pixel through one PSF. If drizzling gave each star, or each part of a lens, a
slightly different PSF, the model leaves residuals that look like signal. They are worst in compact, bright regions such
as the core of the lens galaxy.

## Key results from the literature

- Interlacing would avoid the mixing, but HST pointing errors and distortion usually rule it out
  ([[sources-drizzle#fruchter-hook-2002-the-drizzle-method]]).
- In COSMOS ACS data the output pixel scale mattered much more than `pixfrac` for the aliasing of star shapes. Smaller
  pixels and more dithers reduced it ([[sources-drizzle#rhodes-et-al-2007-aliasing-of-the-drizzled-psf]]).
- The WFC3/IR PSF is severely undersampled, and input pixels land irregularly on a drizzled grid. That makes stars in
  drizzled stacks hard to analyse
  ([[sources-point-spread-functions#anderson-2016-the-wfc3-ir-psf-library]]).
- Drizzle was not designed for bright, unresolved sources. Fourier reconstruction, iDrizzle and IMCOM recover the image
  more exactly, with stricter input needs ([[sources-alternatives-to-drizzle]]).
- SLACS and BELLS ACS images were resampled and stacked, not drizzled ([[sources-strong-lens-reductions]]).

## See also

- [[correlated-noise-in-mosaics]]
- [[effective-psf]]
