---
title: Sampler benchmarks
type: concept
topics: [samplers, benchmarks, profiling, jax]
sources:
  - autofit_workspace_developer/searches_minimal/output/ (local, regenerable)
  - autolens_profiling (local repo, HPC campaign results)
  - autofit_inference/catalogue/search_catalogue.json (pinned commit 3463aa1, protocol gaussian_x3@1)
status: drafted
---

# Sampler benchmarks

## TL;DR

The record of the sampler benchmarking campaigns (April–June 2026):
what was measured, the headline numbers, and where the raw outputs
live. Two tiers of problem: the **minimal 1D Gaussian** (every sampler,
identical data, `searches_minimal`) and **real lensing likelihoods**
(NSS vs Nautilus on MGE / pixelization models, A100 HPC runs in
`autolens_profiling`).

## The diagnostic contract (MLTracker)

`autofit_workspace_developer/searches_minimal/_metrics.py` defines the
shared per-evaluation tracker every minimal script uses. Wrap the
likelihood with `MLTracker.wrap` (or reconstruct per-eval history from
dead/live points for fully-jitted samplers via
`MLTracker.from_log_l_history`) and report:

- **evals-to-ML / time-to-ML** — evaluation index and wall time at which
  the running max log L first comes within 1 nat of the final maximum
  (the headline "how fast does it find the answer" numbers).
- Wall time, sampling time, total evals, time/eval, ESS, log Z,
  max log L, posterior size, n_live.

Any new sampler prototype must honour this contract so its row is
comparable — that is the point of the minimal tier.

## Headline results — minimal 1D Gaussian (2026-06)

From `searches_minimal/output/comparison.txt` (100 data points,
noise 0.01, seed 1):

| Sampler | Wall (s) | Time/eval (ms) | log Z | Note |
|---|---:|---:|---:|---|
| nss_simple (callback) | 53.5 | 1.07 | −73.0 | n_live=50 bails early; evidence unreliable |
| nss_jit (pure JAX) | 12.7 | 0.022 | −57.6 | batched, no host↔device boundary |
| nss_grad (HMC+grad) | 5.2 | 0.002 | −58.1 | fastest wall time; gradient kernel |
| nautilus (NumPy) | 21.0 | 1.30 | −57.5 | CPU baseline; best ESS/eval |
| nautilus (JIT lik.) | 20.8 | 1.28 | −57.5 | JIT alone doesn't help a callback sampler |

Reference log Z ≈ −57.5; all converged samplers agree within ~0.5 nat.
Per-sampler summaries: `searches_minimal/output/*_summary.txt`.

The nautilus pair is the key negative result: **jitting the likelihood
does not speed up a Python-callback sampler** — the win only comes when
the sampler itself batches on-device ([[gpu-nested-sampling]]).

## Headline results — real likelihoods (A100 campaign)

From the `autolens_profiling` HPC runs ("searches first-class" series):

- NSS ≈ **7.5× faster per evaluation** than Nautilus on MGE lens
  models (vmap-batched likelihood).
- NSS **OOMs on pixelization/Delaunay** likelihoods via vmap fan-out;
  fixed by chunked vmap (see [[gpu-nested-sampling]] for the mechanism
  and the Mind prompts that shipped it).
- vmap batch sizing on A100: per-(cell, instrument) batches; MGE
  batches of 64 at AO=3; interferometer/MGE blocked at ALMA-scale and
  above.

Raw outputs, job scripts and result JSON/PNGs live in
`autolens_profiling` (per-run directories; see that repo's AGENTS.md).

## The search catalogue — campaign and evidence pointers

[Insight's wave-1 campaign record](https://github.com/PyAutoLabs/PyAutoInsight/blob/main/tasks/gaussian_x3_search_wave1.md)
is the entry point for the `gaussian_x3` pilot's intent, coverage and interpretation.
Follow [wave 2](https://github.com/PyAutoLabs/PyAutoInsight/blob/main/tasks/gaussian_x3_search_wave2.md)
for its successor campaign. Detailed per-search evidence remains in
[autofit_inference's catalogue](https://github.com/PyAutoLabs/autofit_inference/blob/main/catalogue/search_catalogue.json),
with the [project protocol](https://github.com/PyAutoLabs/autofit_inference/blob/main/wiki/project/protocol_gaussian_x3.md).

The A5 summary previously recorded here used
[catalogue revision 3463aa1](https://github.com/PyAutoLabs/autofit_inference/blob/3463aa19014b6bd83563018568f0fb4a2376f8eb/catalogue/search_catalogue.json).
That source preserves the historical snapshot; consult the campaign and source
catalogue for counts, statuses and protocol thresholds rather than maintaining
another copy here.

The reusable lesson is to distinguish point estimation, posterior inference and
evidence estimation before comparing searches. Exploratory calibration alone
does not establish a speed ranking.

## Lesson: the default inner steps of `af.NSS` are too few

The default 5 inner steps of af.NSS are too few for a reliable log Z, as seen
at 10, 15 and 40 free parameters. blackjax advises at least twice the number
of parameters. On the standard HST problem (15 parameters) one 5-step run put
log Z 8.4 above Nautilus; 30 steps gave 1.0 +/- 0.4 above over five seeds, and
one 45-step run 0.5 below. On a 10-parameter three-Gaussian fit, one of three
5-step runs ended in a wrong mode and another was about 27 low, while 50 steps
was right on all three. With 40 parameters, 5-step log Z scattered by 58.
Every 5-step run with 250 live points or fewer ended in a wrong mode, while
three 5-step runs with 500 found the right one. 40 steps with 250 live points
and 20 steps with 500 also found it, and agree to 2.3 in log Z, one run each.
The error can be high or low, and a good best fit does not show that log Z is
right.

**Revisit if:** The default num_mcmc_steps of af.NSS or its slice kernel
changes.

**Records:**
- [multi-galaxy-hard-n40](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/multi-galaxy-hard-n40.md)
- [phase2_nss_mainline_gate_a_reuse](https://github.com/PyAutoLabs/PyAutoCortex/blob/main/archive/tasks/inference_programme/phase2_nss_mainline_gate_a_reuse.md)
- [search-ext-a3b-nss-preflight](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/10/search-ext-a3b-nss-preflight.md)
- [source-label-switching](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/source-label-switching.md)

## Lesson: a finished Nautilus run can be in the wrong mode

On one simulated three-lens system, single Nautilus runs with 150 live points
finished in a wrong mode, with 40 free parameters (multi-Gaussian sources,
mostly library-default priors) and with 35 (Delaunay source). Max log L was
about 505,000 and 1,193 below its value at the truth. The cause was not
separated from the wide priors or, for the Delaunay source, from the known
demagnified-source solutions. With 500 live points and 40 parameters it had
not finished after 16 h on an A100 or 4 days on a CPU, so whether more live
points fix it is unknown. A finished run at this size is not evidence of the
right mode: check it with a second sampler or start.

**Revisit if:** A Nautilus run with more live points, or with a staged
starting model, finishes on this system.

**Records:**
- [multi-galaxy-hard-n40](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/multi-galaxy-hard-n40.md)
- [multi-galaxy-hard-pixelized](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/multi-galaxy-hard-pixelized.md)
- [source-label-switching](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/source-label-switching.md)

## Benchmark hygiene

- Same seed, same data, same priors across samplers (the minimal tier
  fixes `np.random.seed(1)`).
- Beware `pure_callback` constant-folding under single-JIT — verify
  with `vmap` (honest tracing) before trusting a speedup.
- ESS and log Z agreement, not wall time alone, decide whether a fast
  sampler actually converged (nss_simple's 15-nat log Z error above).

## See also

- [[gradient-optimizer-benchmarks]] — the sibling study on gradient-based
  MAP/optimization (multi-start Adam, SVGD, CMA-ES) on the MGE lens likelihood,
  CPU + A100.
- [[gpu-nested-sampling]] — why the JAX tiers win and where they OOM.
- [[hamiltonian-monte-carlo]] — the gradient kernel behind nss_grad.
- [[initialization-chaining]] — how fast consumers get their start.
- [[nested-sampling]]
