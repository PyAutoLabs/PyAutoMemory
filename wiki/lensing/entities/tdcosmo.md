---
title: TDCOSMO
type: entity
topics: [cosmography, collaboration]
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Strong_Lens/Birrer2020TDCOSMOSIVH0.pdf
---

# TDCOSMO

## What it is

Successor to [[h0licow|H0liCOW]]. TDCOSMO ("Time-Delay COSMOgraphy")
extended the lensed-quasar sample, added new monitoring, and — crucially
— relaxed the power-law assumption that H0liCOW had relied on.

## Key result

TDCOSMO IV (Birrer 2020) allowed an internal mass-sheet transformation
parameterised by a free λ_int, limited only by stellar kinematics. The H0
error grew from ~2% to 8–9% and the central value barely moved.

| Analysis | Lenses | H0 (km/s/Mpc) |
| --- | --- | --- |
| 2020 | 7 time-delay | 74.5 (+5.6/−6.1) |
| 2020, **withdrawn** | with 33 SLACS | 67.4 (+4.1/−3.2) |
| 2025 | 8 time-delay | 71.6 (+3.9/−3.3) |
| 2025 | with SLACS and SL2S | 74.3 (+3.1/−3.7) |
| 2026 | 11 time-delay | 71.1 (+2.4/−2.3) |
| 2026 | with SLACS and SL2S | 71.3 (+2.2/−2.1) |

All are for flat ΛCDM. The 2025 values use Pantheon+ supernovae for Ωm, and
the 2026 values use DES-Dovekie.

**Why one value is withdrawn.** Velocity data from SLACS did tighten the
2020 posterior, on the assumption that both samples come from the same
parent population. The shift to 67.4 was not statistically significant. The
analysis was later found to understate the uncertainty of the SDSS
dispersions behind it, because it left out the covariance between them
([[sources-kinematics|Knabel 2024]]), and the collaboration says the result should be discarded
([[sources-time-delay-cosmography|TDCOSMO 2025]]). The later combinations
use new velocity data, and none returns to 67.4.

## Why it matters

The contrast between [[h0licow]] (mass model fixed, ~2% H0) and TDCOSMO
IV (mass model relaxed, 8–9% H0) became the canonical illustration that
strong-lensing H0 is mass-model-systematic-limited, not data-limited.

## See also

- [[h0licow]]
- [[time-delay-cosmography]]
- [[mass-sheet-degeneracy]]
- [[hubble-tension]]
- [[sources-time-delay-cosmography]]
