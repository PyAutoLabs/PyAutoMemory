---
title: Angular multipoles in lens mass models
type: concept
topics: [lens-modelling, systematics]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Chu2013Multipoles.pdf
  - Strong_Lens/Cohen2024Multipoles.pdf
  - Strong_Lens/Stacey2024MultipolesALMA.pdf
  - Strong_Lens/Amvrosiadis2025M1Multipole.pdf
  - Strong_Lens/ORiodan2024Angularcomplexity.pdf
  - Strong_Lens/vandevyree2022Azimuthal.pdf
  - Strong_Lens/vandevyree2022BoxynessDiscyness.pdf
---

# Angular multipoles

## TL;DR

Beyond the elliptical power-law lies a hierarchy of angular harmonics
(m = 1 lopsidedness, m = 3 isophotal twist, m = 4 boxiness / disciness).
Lens galaxies show all of these at observable amplitudes; omitting them
biases recovered mass-model parameters and contaminates
[[dark-matter-substructure|substructure inference]] at a level
comparable to the signal itself.

## What it is

Decompose the convergence as:

```
κ(θ, φ) = κ_0(θ) + Σ_m a_m(θ) cos(m(φ − φ_m))
```

Common terms:

- m = 1 — lopsidedness (Amvrosiadis 2025).
- m = 3 — isophotal twist; produces image-position residuals at the
  ~milliarcsecond level.
- m = 4 — boxy / discy; common in massive ellipticals (van de Vyvere
  2022).
- m = 4 also captures the "non-ellipticity" of NFW + Sérsic composite
  shapes.

## Why it matters

- Stacey 2024 (ALMA): m=4 multipole signal at the ~1% level in resolved
  arcs is required to fit ALMA data — and absorbing it via subhaloes
  produces false substructure detections.
- Cohen 2024, O'Riordan 2024: angular complexity is the dominant
  systematic for substructure detection in galaxy-galaxy lenses;
  multipoles must be marginalised over.
- **Time-delay cosmography:** a good fit to the images does not show that H0
  is safe ([[sources-multipoles|Al Zaif 2026]], arXiv:2611.17538, a preprint;
  idealised PSF, no kinematics).
  - In mock quads fitted without the multipole, amplitudes of about 2% bias H0
    for a single lens by about 1–2% (m=1), 4–5% (m=3) and 3–6% (m=4; the text
    of the paper says 3–5%). When the lensed arcs are faint, biases of several
    percent can remain with a reduced χ² near 1.
  - Averaged over a population the same paper finds a bias under 1%, if real
    lenses follow its simulated or SDSS shape distributions. If the shapes are
    skewed one way, it finds −1.8% or +1.1% for m=4. It says the true
    distribution is not known.
  - For m=4 alone, the Treu 2026 review reports that TDCOSMO VII
    (arXiv:2112.03932, not read) found under 1%. The two papers find opposite
    signs for m=4, which the later one says is likely due to different
    multipole definitions.
  - We have no measured size for the slope shift, or for real time-delay
    lenses.

## In PyAutoLens

PyAutoLens supports m=1,3,4 multipole `MassProfile` additions to the
primary mass model. The recommended SLaM-derived workflow includes them
as a routine step before declaring a substructure detection.

## See also

- [[mass-models]]
- [[dark-matter-substructure]]
- [[shear-ellipticity-degeneracy]]
- [[sources-multipoles]]
