---
title: GPU / JAX nested sampling
type: concept
topics: [nested-sampling, jax, gpu, vmap, samplers]
sources:
  - Software (NSS, https://github.com/yallup/nss)
status: drafted
archive:  # off-repo PDF provenance from the 2026-05 import (never live paths)
  - Stats/PolyChod2015.pdf
---

# GPU / JAX nested sampling

## TL;DR

JAX-native nested samplers (NSS, jaxns) keep the whole sampling loop —
live points, proposals, likelihood — on the accelerator, evaluating
**batches** of likelihoods via `jax.vmap` instead of one Python call at
a time. On the minimal 1D-Gaussian benchmark this cuts per-evaluation
cost from ~1 ms (Python callback) to ~0.02 ms; on real lensing
likelihoods the A100 campaign measured NSS ~7.5× faster per evaluation
than Nautilus on MGE models. The catch: `vmap` fan-out multiplies
memory, which OOMs inversion-heavy (pixelization/Delaunay) likelihoods
— fixed by **chunked vmap** (split the batch, `lax.map` over chunks).

## What it is

- Classical nested sampling ([[nested-sampling]]) calls the likelihood
  through a Python callback — dynesty, Nautilus, MultiNest. Each call
  crosses the host↔device boundary; the sampler logic runs on CPU.
- JAX nested sampling compiles sampler + likelihood into one XLA
  program. Live-point updates become batched `vmap` evaluations; the
  GPU is kept saturated. NSS (yallup/nss, on the handley-lab BlackJAX
  fork) is the implementation prototyped in this stack; its variants in
  `autofit_workspace_developer/searches_minimal/`:
  - `nss_simple.py` — callback likelihood (baseline; slowest).
  - `nss_jit.py` — pure-JAX likelihood, fully jitted (~0.02 ms/eval).
  - `nss_grad.py` — HMC-kernel sequential Monte Carlo
    (`nss.smc.run_hmc_sequential_mc`), adding `jax.grad` to the batch
    ([[hamiltonian-monte-carlo]]).

## Memory: the vmap fan-out problem

`vmap(likelihood)(batch)` materialises every intermediate for the whole
batch. For MGE/light-profile likelihoods that is fine (A100 batches of
64 at AO=3 in the vmap-batch investigation); for inversion-heavy
likelihoods (pixelization / Delaunay source reconstructions, large
interferometer NUFFTs) the per-sample intermediates are already large,
and the fan-out OOMs even an 80 GB A100. The working fix is **chunked
vmap**: split the live-point batch into fixed-size chunks and loop
(`lax.map` / scan) over them — trading a little parallelism for bounded
memory. This shipped for NSS as the chunked-vmap work (PyAutoMind:
`issued/nss_chunked_vmap_for_inversion_heavy_likelihoods.md`, follow-up
`issued/nss_chunked_init_followup.md`).

## Benchmarking honesty (JAX gotchas)

- `pure_callback` inside a single-JIT likelihood can be **constant-
  folded** by XLA — the "likelihood" is baked in as a constant and looks
  20–30× faster than it is. Benchmark through `vmap` with real traced
  inputs, never a jitted call on concrete values.
- A likelihood closure rebuilt per call busts the JIT cache and re-pays
  compile every evaluation; cache the compiled function on the instance.

## Lesson: time a JAX compile with an empty cache

To time a JAX compile, give each variant its own empty `JAX_COMPILATION_CACHE_DIR`, or
turn the disk cache off with `jax_enable_compilation_cache`. PyAuto turns that cache on
by default for compiles of 1 s or more, so a second run may time a load from disk. The
smoke-test workflow stores every compile. To compare patched variants inside one
process, also call `jax.clear_caches()` between them.

A shared cache folder can change GPU run times too, because JAX stores XLA's tuning
choices beside the compiled code. Use an empty folder for each variant there as well:
one matrix product took 25.5 ms or 4.8 ms on an A100 with the same flags, depending on
which run had filled the folder. That was one 64-bit product on one A100, before Triton
matrix products were switched off by default.

**Revisit if:** PyAutoNerves stops enabling the disk cache by default, or XLA's stored
tuning choices start to depend on the tuning flag. JAX's own compile cache already does.

**Records:**
- [joint-inversion-p2c](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/joint-inversion-p2c.md)
- [jax-cache-default](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/07/jax-cache-default.md)
- [cse-loop-jax-compile](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/cse-loop-jax-compile.md)
- [xla-triton-gemm-off](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/09/xla-triton-gemm-off.md)

## Lesson: count the compiles made outside the likelihood

When a JAX fit is slow, count the traces and compiles made outside the sampler's own
likelihood calls, and test that a second identical call makes none. Visualization, the
check before a search and the timing in its summary have each rebuilt the model's JAX
code instead of reusing it. The cures were:

- NumPy for a derivative at a few points;
- functions defined at module level instead of inside another function;
- reusing the batch shape that the search had already compiled;
- a cache keyed on the values of the inputs.

Find the caller of each trace before fixing it: about 205 s first put down to un-jitted
calls turned out to be three full traces of the likelihood.

An un-jitted JAX derivative is traced each time, JAX finds a compiled loop by the
identity of the functions passed to it, and a new input shape compiles again. Tracing
cost far more than the calculation for a derivative at 3 or 4 points, about 9 s each. It
did not for a million points.

The large times come from one cluster model, Pandora, with 198 galaxies in 7 planes. For
single-lens fits the saving was 0.1 to 2.2 s per visualization. On 26 December 2026 the
`KNearestNeighbor` and `KNNBarycentric` meshes still recompiled on every visualization.

**Revisit if:** A shared test counts compiles on a second call for every mesh and dataset
type.

**Records:**
- [cluster-visualization-hessians](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/cluster-visualization-hessians.md)
- [cluster-likelihood-retrace](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/cluster-likelihood-retrace.md)
- [eager-lax-recompiles](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/eager-lax-recompiles.md)
- [remaining-eager-recompiles-delaunaynn-matern-interferometer](https://github.com/PyAutoLabs/PyAutoMind/blob/main/complete/2026/12/remaining-eager-recompiles-delaunaynn-matern-interferometer.md)

## Why it matters for the PyAuto stack

Nested sampling is the stack's default (evidence for model comparison,
robust multi-modal exploration), so making *it* GPU-native — rather than
only the likelihood — is the highest-leverage sampler work. The measured
A100 results and the OOM boundary define where NSS is deployable today:
parametric/MGE models yes; pixelized-source and ALMA-scale
interferometer likelihoods only via chunking. Raw numbers and where they
live: [[sampler-benchmarks]].

## Key references

- Skilling (2006) — nested sampling; see [[sources-samplers]].
- Handley et al. (2015), arXiv:1506.00171 — PolyChord (slice NS).
- Albert (2020), arXiv:2012.15286 — jaxns.
- Lange (2023), arXiv:2306.16923 — Nautilus (the CPU baseline the
  benchmarks compare against).

## See also

- [[nested-sampling]] — the algorithm family.
- [[hamiltonian-monte-carlo]] — the gradient kernel `nss_grad` embeds.
- [[sampler-benchmarks]] — the campaign record.
- [[jax-ecosystem]] — BlackJAX fork, Equinox, Optimistix.
