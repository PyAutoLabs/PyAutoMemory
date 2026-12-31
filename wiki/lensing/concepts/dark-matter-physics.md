---
title: Dark matter physics from strong lensing
type: concept
topics: [dark-matter, cosmology]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - DarkMatterModels/Bose2016WDMSims.pdf
  - DarkMatterModels/Newton2021ConstraintsSatellites.pdf
  - DarkMatterModels/Robertson2018SIDMsimulation.pdf
  - DarkMatterModels/Navarro1996StructureCDMHalos.pdf
  - Strong_Lens/Enzi2020JointConstraintsthermalRelic.pdf
  - Strong_Lens/Gomez2016_FermionicDM.pdf
---

# Dark matter physics from strong lensing

## TL;DR

Strong-lensing measurements of the [[dark-matter-substructure|subhalo
mass function]], inner-halo densities, and macro-lens slopes all
distinguish among CDM, warm DM, self-interacting DM and fuzzy/scalar
field DM.

## Candidate models the lensing community tests

- **CDM** — Navarro 1996; cusped NFW haloes, no characteristic cutoff
  mass.
- **WDM** — thermal relic; mass function suppressed below about a
  half-mode mass m_hm = 5×10⁸ (m_WDM / 3 keV)^(−10/3) M_⊙
  ([[sources-flux-ratios|Keeley 2025]], eq. 10), so 10^7.8 M_⊙ at 5.6 keV and
  10^7.6 M_⊙ at 6.4 keV. The lensing bound we can show comes from flux ratios of
  31 JWST quasars: m_WDM above 5.6 or 6.4 keV depending on the subhalo prior, at
  Bayes factor 10:1 (Keeley 2025). [[sources-dark-matter-physics|Enzi 2020]] is an
  earlier constraint, not yet checked for a number.
- **SIDM** — self-interactions first form a constant-density core, at scales
  set by σ/m; the halo can later core-collapse and become very dense inside
  (see below). Cluster cores and central galaxy concentrations probe this
  (Robertson 2018).
- **Fuzzy / ULDM** — interferes on the de Broglie scale (~kpc for
  10⁻²² eV); distinctive granular substructure imprint on arcs.
- **Fermionic DM** (Gómez 2016) — degenerate-fermion equation of state
  in haloes.

## SIDM: from core to collapse

- **Speed.** Tidal stripping can speed collapse up in subhaloes, while evaporation by the
  host can delay it ([[sources-dark-matter-physics|Zeng 2023]]; summarised in
  [[sources-flux-ratios|Gilman 2026]]).
- **Lensing strength.** For isolated haloes it falls during core formation, rises in early
  collapse and generally declines again later
  ([[sources-dark-matter-physics|van den Bosch 2026]]).
- **Cross-section.** Suppose the two gravitationally imaged perturbers, in SDSSJ0946+1006
  and JVAS B1938+666, are core-collapsed SIDM haloes of median concentration. An
  isolated-halo fluid model then needs an effective cross-section of roughly
  200–400 cm² g⁻¹ or more. Higher concentration, stripping or baryons would lower this, and
  the model does not yet match the slope of the JVAS B1938+666 object
  ([[sources-dark-matter-substructure|Tajalli 2025]]).

So a dense, steep perturber is not by itself evidence against self-interaction.

## What lensing measures

| Observable                             | Discriminates among                |
|----------------------------------------|------------------------------------|
| Subhalo mass function below 10⁹ M_⊙    | CDM vs. WDM vs. ULDM               |
| Inner subhalo concentration            | CDM vs. SIDM                       |
| Macro-lens slope and core size         | CDM vs. SIDM (clusters)            |
| LOS halo population                    | Same as subhalo mass function      |
| Power spectrum of arc perturbations    | ULDM granularity                   |

## Tensions

- The "Jackpot" J0946+1006 perturber appears overconcentrated for CDM
  expectations (Minor 2021); various explanations — selection,
  baryonic compression, alternative DM.
- Satellite galaxy counts (Newton 2021) consistent with CDM after
  Milky Way completeness corrections.

## Why it matters for PyAutoLens

PyAutoLens users testing DM physics infer the perturber's M and c, then
compare against model-predicted (M, c) distributions. For smooth, spherical
profiles that fit the data well, the projected mass inside the perturber's
**robust radius** hardly depends on the profile assumed. Constraints on slope
or concentration need an arc with radial leverage around the perturber and a
clear imprint on high-S/N pixels
([[sources-dark-matter-substructure|Tajalli 2026]]). Report that mass and
radius beside M and c.

The forward model must support the chosen DM model (e.g. truncated WDM mass function).
SBI tools downstream of PyAutoLens (e.g. Brehmer 2019) compress lensing
data into DM-model posteriors.

## See also

- [[dark-matter-substructure]]
- [[gravitational-imaging]]
- [[flux-ratio-anomalies]]
- [[sources-dark-matter-physics]]
