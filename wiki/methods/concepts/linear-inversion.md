---
title: Regularized linear inversion
type: concept
topics: [linear-inversion, regularization, linear-algebra, numerics]
sources: []
status: drafted
---

# Regularized linear inversion

## TL;DR

A linear inversion solves for the intensities of a source or light model by least
squares. For a pixelized source, a regularization matrix is added to the curvature
matrix, so that pixels the data barely constrain still have a stable solution. This
page holds numerical lessons from PyAuto's own inversions. For the method and the
choice of scheme, see [[source-reconstruction]] and [[regularization]].

## Lesson: compare a fixed number with the matrix's own scale

Before a source inversion adds a fixed number to a matrix, or treats values below a
fixed number as zero, compare that number with the matrix's own values at the ends of
the coefficient priors and for images in counts. Fixed numbers in PyAutoArray were too
large or too small for some allowed fits:

- a 1e-8 on the diagonal of the Adapt, Constant and adaptive Matern matrices;
- a zero threshold of 2.2e-16 x n in the CPU positive-only solver;
- a 1e-3 on the curvature matrix diagonal of linear light, such as a multi-Gaussian
  expansion.

Depending on the case, the cure was to scale the number to the matrix's own values or
to remove it. Scaling is not always enough: in trials it still left evidence errors of
about 5 for the `AdaptSplitZeroth` classes, and removing the number did not.

One test problem does not clear a fixed number. The 1e-3 was checked in one, with the
noise changed by factors of 0.5 to 2, and left alone. It was later found to make fits
of data in counts badly wrong, with no error. Ordinary checks can miss this: the Adapt
fault changed no result for the two real lenses in electrons per second.

The faults in the list are fixed, so they show the pattern and not current behaviour.
`ConstantZeroth` still adds a fixed 1e-8, which is filed as an open bug. In the four
likelihoods where it was checked, the models hit by the solver fault were all very poor
fits. Whether it changed any past fit was not tested.

**Revisit if:** Regularization matrices are rescaled to order one before they are used,
or `ConstantZeroth` and the `MaternKernel`, Gaussian and Exponential kernels stop using a
fixed jitter by default.

**Records:**
- [adapt-fixed-jitter-wrong-at-tiny-coefficients](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/adapt-fixed-jitter-wrong-at-tiny-coefficients.md)
- [constant-jitter-wrong-at-tiny-coefficients](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/constant-jitter-wrong-at-tiny-coefficients.md)
- [matern-relative-jitter](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/matern-relative-jitter.md)
- [fnnls-stops-before-the-solution](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/fnnls-stops-before-the-solution.md)
- [mge-fits-independent-of-units](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/mge-fits-independent-of-units.md)
- [curvature-floor-scale-aware-prototype](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/08/curvature-floor-scale-aware-prototype.md),
  the earlier check that left the 1e-3 alone

## Lesson: before removing a jitter, test what only it was holding

Before removing or shrinking a term that keeps an inversion matrix positive-definite,
test fits in which that term may be the only thing holding a direction:

- two or more pixelized sources;
- mesh pixels with no neighbours, such as Delaunay vertices at the same position;
- more mesh pixels than the data constrain;
- a coefficient of zero.

Removing the fixed 1e-8 from the Adapt matrices corrected the evidences of ordinary
one-source fits, and PyAutoArray's full test suite passed. But on `main`, fits with two
or more pixelized sources then failed or gave unstable evidences, and `Adapt` and
`AdaptPower` fits failed if a mesh pixel had no neighbours. A fix for both merged the
next day.

With two sources, raising one and lowering the other by the same amount changes neither
the data nor the smoothness, so only the jitter held that combination. The evidence
calculation now holds it. In a test of 12 lens models with two Adapt sources, 5 failed
on `main`, and none failed before the removal or after the fix. That fix was not tested
on a full-size HST fit. Fits at coefficients of about 1e-4 and below can still be
rejected when the data do not constrain every pixel.

**Revisit if:** The test suite covers two sources and pixels with no neighbours for every
regularization scheme. It now covers them for some.

**Records:**
- [constant-jitter-wrong-at-tiny-coefficients](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/constant-jitter-wrong-at-tiny-coefficients.md)
- [adapt-fixed-jitter-wrong-at-tiny-coefficients](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/adapt-fixed-jitter-wrong-at-tiny-coefficients.md)

## See also

- [[autodiff-implicit-diff]] — gradients through the positive-only solve, and other
  numerical lessons.
- [[sources-linear-algebra]] — references.
