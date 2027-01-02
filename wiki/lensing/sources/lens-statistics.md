---
title: Sources — lens statistics
type: sources
topics: [populations]
status: stub
---

# Sources: lens statistics

## Sonnenfeld 2021 — stats I

**Canonical BibTeX key:** `Sonnenfeld2021I`
**Reference:** Statistical strong lensing. I. Constraints on the inner structure of galaxies from samples of a thousand lenses; arXiv:2102.08973; doi:10.1051/0004-6361/202140549; A&A 651, A18
**Concepts:** [[lens-statistics]]

**Supports:**
- Its title and reference only. The paper has not been read, and which data it uses is not checked.

**Use when:**
- Naming part I of the series.

**Do not use for:**
- Any result, or a statement that it analyses HSC lenses, without checking the paper text.

## Sonnenfeld 2021 — stats II

**Canonical BibTeX key:** `Sonnenfeld2021`
**Reference:** Statistical strong lensing: II. Cosmology and galaxy structure with time-delay lenses; arXiv:2109.00009; doi:10.1051/0004-6361/202142062; A&A 656, A153
**Concepts:** [[lens-statistics]]

**Supports:**
- Addresses Statistical strong lensing: II. Cosmology and galaxy structure with time-delay lenses as the verified public title/reference scope for this source.
- Provides citable context for [[lens-statistics]] when the claim is limited to that verified scope.

**Use when:**
- Citing the paper for its verified title/reference scope: Statistical strong lensing: II. Cosmology and galaxy structure with time-delay lenses.

**Do not use for:**
- More specific quantitative results, modelling assumptions, or interpretation beyond the verified title/reference metadata without checking the paper text.


## Sonnenfeld 2022 — stats III

**Canonical BibTeX key:** `Sonnenfeld2022`
**Reference:** Statistical strong lensing: III. Inferences with complete samples of lenses; arXiv:2109.13246; doi:10.1051/0004-6361/202142301; A&A 659, A132
**Concepts:** [[lens-statistics]], [[selection-effects]]

**Supports:**
- A formalism for inferring the properties of galaxies from a lens sample with a known selection function.
- A test of it on simulated data: 10^5 galaxies, of which 867 are lenses. The author says that more work is needed to apply it to real samples.

**Use when:**
- Citing how to include selection in a population model of lenses.

**Do not use for:**
- Measurements of real HSC lenses: none is analysed. HSC supplies the magnitude limit and a check on the source density.

## Li 2023 — lens populations

**Canonical BibTeX key:** `Li2024`
**Reference:** Cosmology from large populations of galaxy-galaxy strong gravitational lenses; arXiv:2307.09271; doi:10.1093/mnras/stad3514; MNRAS
**Concepts:** [[lens-statistics]]

**Supports:**
- Addresses Cosmology from large populations of galaxy-galaxy strong gravitational lenses as the verified public title/reference scope for this source.
- Provides citable context for [[lens-statistics]] when the claim is limited to that verified scope.

**Use when:**
- Citing the paper for its verified title/reference scope: Cosmology from large populations of galaxy-galaxy strong gravitational lenses.

**Do not use for:**
- More specific quantitative results, modelling assumptions, or interpretation beyond the verified title/reference metadata without checking the paper text.


## Geng 2025 — SL scaling relations

**Canonical BibTeX key:** `Geng2025`
**Reference:** Investigating the Redshift Evolution of Lensing Galaxy Density Slopes via Model-Independent Distance Ratios; arXiv:2501.02577
**Concepts:** [[lens-statistics]], [[kinematics-and-lensing]]

**Supports:**
- Lensing with velocity dispersions gives dγ/dz = −0.20 ± 0.12 for the total mass slope, from 132 lenses with dispersions known to better than 20%, out of a compilation of 161 (LSD, SL2S, SLACS, S4TM, BELLS, BELLS GALLERY).
- Its fits to binned data give steeper values: −0.32 ± 0.10 and −0.40 ± 0.07.
- γ rises with velocity dispersion, by 0.59 ± 0.13 per factor of ten in σ; it notes that earlier studies disagree on this.
- It reports that lensing-only studies prefer a positive trend.

**Use when:**
- Citing the redshift trend of the mass slope from lensing with dynamics.

**Do not use for:**
- An established trend: it is under 2σ in the main fit, and no selection function is modelled.

## Euclid Collaboration: Nersesian 2026 — ECLIPSE D, DR1 lens photo-z and stellar populations

**Canonical BibTeX key:** `EuclidDR1EclipseD`
**Reference:** Euclid Data Release 1 (DR1). Euclid Lens Identification Pipeline and Scientific Exploration (ECLIPSE) D: Photometric redshifts and the first census of strong lenses in the galaxy evolution framework; arXiv:2611.15877 (intended for the A&A Euclid DR1 special issue)
**Concepts:** [[lens-statistics]], [[selection-effects]], [[pyautolens]]

**Supports:**
- A homogeneous catalogue of photometric redshifts and physical properties for 9538 galaxy-scale strong lenses from the Euclid DR1 sample.
- Uses deblended lens photometry from PyAutoLens modelling of Euclid and ground-based images, avoiding the lens/source blending that limits standard catalogue photometry.
- Photo-z from Phosphoros template fitting; stellar mass, SFR, age and metallicity from Prospector SED fits (non-parametric SFH, Salpeter IMF), checked against spectroscopic redshifts and external surveys.
- Lenses span 0.13 ≲ z_phot ≲ 1.98 (median 0.68 +0.33/-0.29), dominated by massive quiescent galaxies with M* in [10^10, 10^12.1] M_sun and median log M*/M_sun = 11.39 +0.29/-0.33.

**Use when:**
- Citing the redshift and stellar-mass distribution of the Euclid DR1 lens population, or deblended-photometry SED fitting of lens galaxies.

**Do not use for:**
- Lens-model quality or Einstein-radius statistics (use `EuclidDR1EclipseC`), or spectroscopic redshifts.

## Euclid Collaboration: Bergamini 2026 — DR1 NISP spectroscopy of lensed arcs

**Canonical BibTeX key:** `EuclidDR1NISPArcs`
**Reference:** Euclid Data Release 1 (DR1). NISP spectroscopy of gravitational arcs and multiple images; arXiv:2611.15891 (intended for the A&A Euclid DR1 special issue)
**Concepts:** [[lens-statistics]], [[cluster-lensing]], [[lensed-source-science]]

**Supports:**
- Proof of concept that Euclid NISP slitless spectra give source redshifts and emission-line images for lensed features: four systems (giant arcs in SPT-CLJ0411-4819 and Abell 2280, a quadruply imaged AGN candidate behind a z=0.68 galaxy, and a galaxy-scale Einstein ring at z_d=0.235).

**Use when:**
- Arguing that Euclid's own spectroscopy can supply source redshifts for its lens sample.

**Do not use for:**
- Redshift success rates across the DR1 lens population; only four systems are analysed.

## Geng 2026 — PAU narrow-band photo-z of lens and source

**Canonical BibTeX key:** `Geng2026`
**Reference:** The PAU Survey: Dissecting strong-lensing systems with narrow-band photometric redshifts; arXiv:2611.14229
**Concepts:** [[lens-statistics]], [[lens-finding]]

**Supports:**
- Lens-model-informed photometry (component regions from broad-band models, point-reflection subtraction) with PAU narrow bands plus HSC/CFHT broad bands recovers separate lens and source photo-z on eight known lenses: all eight lens peaks within |δz| ≤ 0.014 of spectroscopy and four source peaks (z_s ≤ 1.23) within 0.025; symmetric subtraction cuts the median source |δz| from 0.336 to 0.071.

**Use when:**
- Citing narrow-band photometry as a route to source redshifts for blended survey lenses.

**Do not use for:**
- Calibrated photo-z uncertainties or blind candidate performance; the authors say both are still pending.

## Jiang 2026 — mass slope with a selection model

**Canonical BibTeX key:** `Jiang2026`
**Reference:** The mass density slope of early-type galaxies: newest results from the redshift distribution of strong gravitational lenses; arXiv:2611.20141
**Concepts:** [[lens-statistics]], [[selection-effects]]

**Supports:**
- From the redshift distribution of 200 lenses, γ = 2.00 (+0.07/−0.15) at z < 0.5 and 1.81 (+0.17/−0.21) at 0.6 < z < 1.0 (31 lenses). The authors call the difference suggestive and not a detection.
- Including the part of selection that depends on lens-galaxy brightness hardly changes these values.
- In an exploratory run with the velocity dispersion function also free, the high-redshift value is 1.96 (+0.22/−0.31) with selection and 1.67 (+0.22/−0.12) without.

**Use when:**
- Citing a slope study that models part of the selection.

**Do not use for:**
- A test independent of `Geng2025`: it includes the same compilation of 161 lenses.
- A full selection function: only effects that change with lens redshift are modelled.

## See also

- [[lens-statistics]]
- [[selection-effects]]
