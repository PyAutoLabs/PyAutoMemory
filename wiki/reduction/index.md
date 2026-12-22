# Data Reduction Wiki: Index

See [AGENTS.md](AGENTS.md) for the scope. These pages are background: they don't show that a reduction works in
PyAutoReduce.

## Concepts

- [[undersampling-and-drizzling]]: why combining exposures can damage sharp features, and what the settings do.
- [[correlated-noise-in-mosaics]]: why the noise in a drizzled image looks smaller than it is.
- [[effective-psf]]: how a PSF is built from stars when the pixels are large.

## Sources

| Question | Page |
|---|---|
| What does drizzle do? What are `pixfrac` and the output scale? | [[sources-drizzle]] |
| Why is my measured noise too low? What does a weight map mean? | [[sources-correlated-noise]] |
| Is there something better than drizzle? | [[sources-alternatives-to-drizzle]] |
| How do I get a PSF from stars? | [[sources-point-spread-functions]] |
| How are cosmic rays removed? What are the trails on CCD images? | [[sources-cosmic-rays-and-cte]] |
| How did SLACS, BELLS or SL2S reduce their lens images? | [[sources-strong-lens-reductions]] |
| How do I handle the PSF and distortion of Keck images? | [[sources-keck-adaptive-optics]] |

## Compilation log

- [log.md](log.md)
