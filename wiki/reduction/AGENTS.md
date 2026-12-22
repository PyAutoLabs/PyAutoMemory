# Data Reduction Wiki

What the literature says about turning telescope exposures into images, noise maps and PSFs that can be
modelled: combining exposures, correlated noise, PSFs from stars, cosmic rays, and the reductions behind
published strong-lens samples.

## Schema

Inherits [`../AGENTS.md`](../AGENTS.md): page types, naming, `[[wiki-links]]`, frontmatter and status flags.
This file differs only on scope.

## Scope

HST (ACS, WFC3), Keck NIRC2 and one JWST NIRCam paper. ALMA is not covered yet.

Outside this wiki:

- **Can PyAutoReduce do this reduction?** Its own maturity record decides:
  `PyAutoReduce:autoreduce/maturity.yaml`. Never answer that from a page here.
- **Our own measurements:** the Cortex ledgers `reduce_hst_f160w` and `reduce_hst_f814w`.
- **How to use PyAutoReduce:** the public
  [autoreduce_assistant](https://github.com/PyAutoLabs/autoreduce_assistant).
- **Charge transfer in depth:** [`../cti/`](../cti/index.md).

## Source pages

Each paper has a **Read** line saying how much of it was read. "Abstract only" means the claims listed are the
abstract's: read the paper before leaning on anything more specific.
