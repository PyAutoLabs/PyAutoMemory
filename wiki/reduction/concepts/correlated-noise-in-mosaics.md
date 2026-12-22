---
title: Correlated noise in mosaics
type: concept
topics: [noise, drizzle, weight-map]
sources:
  - Fruchter & Hook 2002
  - Casertano et al. 2000
  - Bayer et al. 2023a
status: drafted
---

# Correlated noise in mosaics

## TL;DR

Neighbouring pixels in a drizzled image share input pixels, so their noise is correlated. The scatter from pixel to pixel
then understates the noise on larger scales, such as a lensed arc. The size of the effect is best measured on blank sky.

## What it is

The noise correlation ratio R is the noise per pixel over a large area, divided by the scatter of single output pixels.
For many evenly spread dithers it depends only on r = `pixfrac` / scale, where scale is the output pixel size in input
pixels: R = r / (1 - 1/(3r)) for r >= 1, and R = 1 / (1 - r/3) for r <= 1.

## Why it matters

A pixel-by-pixel chi-squared assumes independent noise. On a mosaic that assumption fails, so a noise map can be right
for single pixels or right for larger regions, but not both.

Two noise estimates must not be mixed up. A weight map may already be scaled so that 1/sqrt(weight) is right over
large areas. Multiplying that by R corrects twice.

## Key results from the literature

- The formulae for R assume uniform, filled dithers. With a few exposures R varies across the image
  ([[sources-correlated-noise#fruchter-hook-2002-the-noise-correlation-ratio]]).
- The Hubble Deep Field South weight maps were designed so that 1/sqrt(weight) holds over large areas
  ([[sources-correlated-noise#casertano-et-al-2000-weight-maps-that-give-the-right-noise]]).
- In WFC3/UVIS lens images, blank sky gave a usable noise estimate only when it was drizzled with the same settings as
  the science image ([[sources-correlated-noise#bayer-et-al-2023a-correlated-noise-in-lens-images]]).
- SL2S kept the detector's grid for its WFPC2 images to avoid correlated noise ([[sources-strong-lens-reductions]]).

## See also

- [[undersampling-and-drizzling]]
