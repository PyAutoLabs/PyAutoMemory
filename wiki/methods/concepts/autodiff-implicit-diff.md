---
title: Automatic differentiation of PyAuto likelihoods
type: concept
topics: [autodiff, jax, gradients, finite-differences, inversions, hmc]
sources:
  - autolens_workspace_developer/jax_profiling/gradient/ (probes + README)
  - autolens_workspace_test/scripts/jax_grad/ (FD correctness tests)
  - arXiv:2606.30620 (Enzi et al., RTU grids) — canonical key `Enzi2026`; see [[sources-source-reconstruction#enzi-2026-ray-guided-transformed-uniform-rtu-grids]]
  - PyAutoArray PR #281 (closed unmerged)
status: drafted
---

# Automatic differentiation of PyAuto likelihoods

## TL;DR

As of the 2026-07 gradient audit (autolens_workspace_developer#87): every
**smooth** PyAutoLens likelihood is not just traceable but **finite-difference
validated** under `jax.grad` — parametric light profiles (Sérsic, linear
Sérsic, MGE through the positive-only NNLS solve), the point-source
source-plane χ² (including magnification-via-Hessian, i.e. third derivatives
of the deflection potential), and the weak-lensing `FitWeak` likelihood.
The two structural holes are **mesh discreteness** (Delaunay: `pure_callback`
with no JVP rule → hard error; rectangular adaptive: piecewise-smooth bin
assignment) and the **image-plane point-source solver** (triangle-tiling
forward solve, not differentiable by construction).

## What "validated" means

Finiteness of `jax.grad` output catches nothing interesting — silently zeroed
cotangents, dropped `stop_gradient` terms and wrong custom VJPs all produce
finite numbers. The audit's bar is agreement with central finite differences
parameter-by-parameter (`jax_grad/util.py`): autodiff on the eager likelihood,
FD sweep on a jitted one, guarded by an eager-vs-jit base-point check so
`pure_callback` constant-folding cannot fake the comparison (float64
throughout; per-parameter step `1e-5 * max(|x|, 0.1)`).

## Traps discovered (worth remembering)

- **NNLS dead zones**: the positive-only linear solve zeroes components whose
  amplitude would be negative — at a bad evaluation point (e.g. prior-median
  lens bulge with r_eff ≈ 15" flooding a 3" mask) the source amplitude is 0
  and every source *and mass* gradient is legitimately, correctly zero.
  Gradient tests must anchor near a live configuration and assert liveness;
  HMC/NUTS on linear-profile models will encounter genuine plateaus.
- **Zero gradients can be correct**: distinguish "gradient is zero because the
  parameter has no positional information" (flux, H0 in a positions-only fit)
  from "gradient is zero because a frozen structure ate it". FD agrees with
  the former and exposes the latter.
- **The adaptive-mesh staircase (headline finding)**: `RectangularAdaptDensity`
  with pixelization over-sampling 1 makes the likelihood **exactly
  piecewise-constant in every mass/shear parameter** — LL is bit-identical
  under ≤1e-6 shifts, because the empirical rank-space CDF transform
  (`create_transforms`) is invariant under order-preserving deformations of
  the traced grid when queries coincide with knots. Autodiff's zero is the
  *correct* a.e. derivative; naive FD "gradients" there are discontinuity
  artifacts. Controls: `RectangularUniform` is exactly smooth (AD = FD to
  7 s.f.); over-sampling > 1 restores a smooth mass signal via sub-pixel
  strain — full 14-param FD sweeps at os_pix=4 validate both adaptive meshes,
  including `RectangularAdaptImage` in the full production shape
  (`reg.Adapt` + `AdaptImages` + border relocator, ≤ ~1% on mass;
  `AdaptDensity` ≤ ~3%; FD drifts toward AD as h→0, so the residue is FD
  staircase contamination). Imaging production-config gradient mass inference
  is therefore certified; only the os_pix=1 adaptive corner is unusable —
  **and interferometer is that corner by construction** (its pixelization has
  no over-sampling): on the production sparse-operator path
  (`TransformerDFT` + `apply_sparse_operator(use_jax=True)` +
  `RectangularAdaptDensity` + `reg.Adapt`) every mass/shear gradient is
  correctly zero and, with no lens light in interferometer models, there are
  no usable gradients at all. Interferometer gradient work needs
  `RectangularUniform` (FD-validated on the same sparse path) until a
  smooth-density transform exists. Interferometer parametric light profiles
  (standard + linear Sérsic through the DFT) are FD-certified ≤ ~1e-6. Key distinction vs the paper
  (arXiv:2606.30620): Enzi et al. build the CDF from a *smooth* density, not
  empirical point ranks — that is what makes their RTU formulation fully
  differentiable. The old `jnp.interp` vjp explosion (PyAutoArray PR #281,
  closed unmerged) is moot on the refactored code — do not re-land it.
- **The spline meshes are the prior attempt at exactly this** (and are the
  PyAuto analogue of the Enzi et al. RTU formulation, `Enzi2026`,
  [[sources-source-reconstruction#enzi-2026-ray-guided-transformed-uniform-rtu-grids]]):
  `RectangularSplineAdapt{Density,Image}` (PyAutoArray PR #289, 2026-04-22,
  opt-in, built "for gradient-based samplers": deg-11 polynomial fit to the
  inverse empirical CDF at Chebyshev nodes + Hermite inversion). Measured
  2026-07-09: they DO break the rank invariance (AD live on all params even
  at os_pix=1) but the likelihood surface is noisy — eager-vs-JIT LL gap
  ~15, FD erratic across h=1e-7..1e-5 — matching #289's shipped
  "oscillations" limitation; noise suspects are the
  `_enforce_strict_monotone` eps-jitter, polyfit conditioning, and the
  inversion table. A 727-line jax-friendly spline-interpolator refactor is
  parked in PyAutoArray stash@{0} (Mind parked.md `rectangular-spline-cdf`,
  2026-05-08). Fix path: de-noise the spline chain or leapfrog to a
  kernel-density CDF; then FD-certify incl. the interferometer sparse path.
- **Frozen Delaunay connectivity** would give exact gradients almost
  everywhere (connectivity is piecewise-constant), but today the path
  hard-errors: `pure_callback` has no JVP rule — a `custom_jvp` zero-rule
  wrapper is the unblocking step.

## Lesson: check gradients away from exact symmetry

A likelihood gradient can be wrong or NaN at a perfect circle, or at exactly
zero ellipticity or shear, and right a short way off. Check it at a second
point too. One case was wrong at the circle and correct 1% away; another was
wrong only for ellipticity components below 5e-5.

The two mass-profile faults behind this are fixed (PyAutoGalaxy#634 and #862),
so they show the pattern and not current behaviour. The 1% result comes from
laptop trials that were not committed.

**Revisit if:** The Gaussian light profile's gradient at the exact circle is
fixed.

**Records:**
- [lens-gradient-continuity](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/lens-gradient-continuity.md)
- [mge-clamp-ell-comps-gradient](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/mge-clamp-ell-comps-gradient.md)
- [jax-grad-nan-zero-components](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/09/jax-grad-nan-zero-components.md)

## Lesson: a clip can leave finite but wrong function values

A clip that avoids a NaN at a singular point can leave finite but wrong values
around it, in the function and in its derivatives. A clip at 1e-6 scale radii
in the NFW profile left the convergence 5.6% and the shear 16% wrong at 1e-6
scale radii, for axis ratio 0.5 in one direction; the error changes with axis
ratio and direction. At 1e-12 scale radii both were more than 50% wrong in
that case. Compare such code with a high-precision reference close to the
point. Neither automatic differentiation nor finite differences of a function
that is itself clipped are a valid reference.

These faults are fixed, the multi-Gaussian one in JAX only: NumPy keeps its
0.9999 clamp by design. The size of the error does not carry over to other
profiles.

**Revisit if:** Never for the pattern. The remaining clip noted in the NFWSph
deflections may be removed.

**Records:**
- [nfw-centre-clip](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/nfw-centre-clip.md)
- [nfw-shear-foci](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/nfw-shear-foci.md)
- [chameleon-precision](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/chameleon-precision.md)
- [mge-clamp-ell-comps-gradient](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/mge-clamp-ell-comps-gradient.md)

## Lesson: check hypergeometric series at the edges of the priors

Compare a mass profile's hypergeometric series, or JAX's own `hyp2f1`, with a
high-precision reference out to the edges of its priors. A sum of 20 terms was accurate
for round lenses and badly wrong for flat ones, and JAX's `hyp2f1` was wrong for
arguments below -1.

- **JAX's `hyp2f1`:** Pfaff's transformation, which brings such arguments inside the unit
  circle, fixed it by itself.
- **`PowerLawBroken`:** it needed the transformation and 200 terms instead of 20, because
  the transformed series still converges slowly for flat lenses. More terms alone cannot
  help where the original series diverges, below an axis ratio of 1/3. There the 20-term
  sum gave deflections with the wrong sign, by about 0.25, with no warning.
- **Check the transformed form too.** It is not better everywhere: in SciPy it was less
  accurate than the direct call at high concentrations, so NumPy keeps the direct call.
- **`PowerLaw`:** choosing the number of terms from the axis ratio works in NumPy, tested
  for axis ratios of 0.05 to 0.99. JAX still uses a fixed 20 terms. The one
  variable-length version tried was 125 times slower than 20 terms at the flattest shape
  allowed, and one small test likelihood moved by at most 0.005575.

That likelihood used one 7x7 image, so it does not show that the 20-term error is harmless
for real data. The error is above 1e-4 over 0.057 of the default prior. The
`PowerLawBroken` and `gNFWVirialMassConcSph` faults are fixed. `PowerLawBroken` is now
accurate to about 6e-14 down to an axis ratio of 0.1, and less accurate for flatter lenses.

**Revisit if:** The JAX `PowerLaw` changes its number of terms, or JAX fixes `hyp2f1` for
arguments below -1.

**Records:**
- [power-law-broken-high-ellipticity](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/power-law-broken-high-ellipticity.md)
- [gnfwvirialmassconcsph-gives-kappa-s-1e-171-under](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/11/gnfwvirialmassconcsph-gives-kappa-s-1e-171-under.md)
- [numpy-deflections-p3](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/09/numpy-deflections-p3.md)
- [power-law-omega-convergence](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/08/power-law-omega-convergence.md)

## Lesson: ties can make NumPy and JAX evidences differ

If NumPy and JAX give different evidences for a pixelized source, first check
that JAX is running in 64-bit. Then look for ties: traced coordinates equal to
within rounding (about 4e-16, not only exactly equal), or points lying on mesh
triangle edges. Seen with unlensed grids (15.5 in log likelihood) and lenses
symmetric about a grid axis (up to 0.008), both on the Bilinear adaptive
rectangular meshes and both now fixed, and with triangle-mesh vertices on a
square lattice (5% of the evidence in a 69-pixel test, not fixed). For the
lattice case, move the vertices off the lattice in parity tests. Keep
symmetric lenses in tests of the rectangular meshes, since they now agree and
would catch a regression.

**Revisit if:** The triangle assignment of points on an edge is made the same
in both backends.

**Records:**
- [rank-cdf-rounding-ties](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/rank-cdf-rounding-ties.md)
- [joint-inversion-p6](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/joint-inversion-p6.md)
- [mixed-precision-inversion-gap](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/09/mixed-precision-inversion-gap.md)
- [rectangular-parity-absolute-bound](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/11/rectangular-parity-absolute-bound.md)

## Where things live

- Status table + per-likelihood write-ups:
  `autolens_workspace_developer/jax_profiling/gradient/README.md`.
- FD correctness tests (repeatable): `autolens_workspace_test/scripts/jax_grad/`.
- Related: [[hamiltonian-monte-carlo]] (why gradients matter),
  [[gpu-nested-sampling]], [[jax-ecosystem]].
