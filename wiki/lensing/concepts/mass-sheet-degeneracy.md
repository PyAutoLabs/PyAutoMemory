---
title: Mass-sheet degeneracy
type: concept
topics: [degeneracies]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Birrer2020TDCOSMOSIVH0.pdf
  - Strong_Lens/Wertz2018PySPT.pdf
  - Strong_Lens/Tagore2017_Error_On_Ho.pdf
---

# Mass-sheet degeneracy (MSD)

## TL;DR

Multiply a lens's convergence by a constant λ, add a uniform sheet of
convergence (1 − λ), and rescale the source plane by λ. Every image
position, image shape and flux ratio stays the same, but **time delays**
are multiplied by λ. This is the mass-sheet degeneracy: it is the dominant
systematic in [[time-delay-cosmography|H0 from strong lensing]].

Formally:

```
κ(θ) → λ κ(θ) + (1 − λ),   β → λ β,   Δt → λ Δt
```

λ = 1 means no change. The [[einstein-radius|Einstein radius]], and the
total projected mass inside it at fixed distances, do not change either.

## What it is

The lens equation is invariant under the transformation above for any
constant λ. It arises in two ways:

- **Line-of-sight:** a real sheet of mass along the line of sight, with
  convergence κ_ext. λ = 1 − κ_ext takes a model fitted without the sheet
  to the true mass, and multiplies the inferred H0 by the same factor
  ([[external-convergence-shear]]).
- **Internal:** the same transformation applied to the lens's own profile,
  so there is no separate sheet. It changes the profile's normalisation,
  and changes its slope by an amount that depends on radius.

Imaging of one source plane, with no prior on the mass profile, cannot
break the degeneracy, because it measures only relative deflections and
magnifications.

## What limits it

Each route reaches a different part of the problem:

- **Source size or luminosity**, if known independently — limits the
  product of the two kinds, because the source size scales by λ.
- **Stellar kinematics of the lens** — the velocity dispersion depends on
  the mass itself, and very nearly limits the product. The precision is set
  by the velocity errors, and by what is assumed about stellar orbits and
  the lens's shape in depth ([[kinematics-and-lensing]]).
- **Galaxy counts along the line of sight** — limit κ_ext only. They say
  nothing about an internal transformation. Weak lensing is also used for
  κ_ext; which kinds it limits is not recorded here.
- **A second source plane** — given a prior on the relative expansion
  history, but not on H0, imaging constrains one combination of the two
  planes' sheets. It is forecast to improve H0 from a time-delay lens by up
  to ~50% ([[sources-degeneracies-systematics|Johnson 2026]]). In
  simulations, the first source's own mass biases double-plane distance
  ratios ([[sources-degeneracies-systematics|Bowden 2026]]).
- **Time delays with cosmology held fixed** — an external cosmology turns
  the delays into a limit on λ
  ([[sources-time-delay-cosmography|Li 2026, WFI2033]]). The result cannot
  then be used to measure that same cosmology.

## The Source Position Transformation (SPT)

The MSD is a special case of the more general **Source Position
Transformation** ([[sources-degeneracies-systematics|Schneider & Sluse, Wertz 2018]]):
any radial reparameterisation of the source plane that leaves multiple
images consistent acts as an approximate degeneracy. The pySPT code
formalises this.

## Why it matters for PyAutoLens

- For science cases that quote **absolute** masses or H0, MSD must be
  limited by external data or strong priors. PyAutoLens supports passing
  external velocity-dispersion or κ_ext priors into the inference. The
  exception is the total projected mass inside the Einstein radius, which
  is unaffected.
- For science cases that quote **relative** quantities (image positions,
  flux ratios, subhalo detections), MSD is mostly benign — but a hidden
  internal MSD can mimic a change in the radial slope γ
  ([[radial-angular-degeneracy]]).
- **Subhalo masses are not relative.** A subhalo's convergence, and so its
  projected mass at fixed distances, is multiplied by λ with the rest of
  the lens. Nothing recorded here shows whether that matters next to other
  errors.

## Recent developments

- **Relaxing the power law (2020).** TDCOSMO IV
  ([[sources-time-delay-cosmography|Birrer 2020]]) allowed an internal MSD
  limited only by stellar kinematics. Its seven time-delay lenses gave
  H0 = 74.5 (+5.6/−6.1) km/s/Mpc: an 8–9% error instead of ~2%, with the
  central value essentially unchanged.
- **The lower 2020 value is withdrawn.** Adding 33 SLACS lenses gave
  67.4 (+4.1/−3.2), near Planck. The shift was not statistically
  significant, and the collaboration has since said the value should be
  discarded ([[sources-time-delay-cosmography|TDCOSMO 2025]]).
- **With better kinematics the shift does not return.** H0 from the
  time-delay lenses is 71.6 (+3.9/−3.3) in 2025 and 71.1 (+2.4/−2.3) in
  2026. [[tdcosmo]] has every value and what went into it.
- **Double-source-plane lenses.** In SDSS J0946+1006 the imaging fits well
  with or without kinematics, and the kinematics decides which cosmology is
  preferred ([[sources-gr-cosmology|Ballard 2026]]).

## See also

- [[time-delay-cosmography]]
- [[source-position-transformation]]
- [[radial-angular-degeneracy]]
- [[external-convergence-shear]]
- [[sources-degeneracies-systematics]]
