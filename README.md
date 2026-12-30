# MGDATTSS

Quantifies alternative tandem transcription initiation from indexed BAMs. Adds a C++17 DTUI reader based on the DATTSS workflow.

The accelerated entry point takes annotated first-exon regions as input. The benchmark covers DTUI table generation.

This repository builds on [ZhaozzReal/DATTSS](https://github.com/ZhaozzReal/DATTSS). See the [baseline documentation](https://github.com/MikeGong1/MGDATTSS/blob/e2c75247d4b74eba5333e2fd550fd1a93548d194/README.md) and the [MG source revision](https://github.com/MikeGong1/MGDATTSS/tree/a25aee2a4f5b27c0bd840e0cbdbe4cde12e3b1da) for the two code snapshots.

## What changed

- [mg/bam.hpp](mg/bam.hpp) — Groups target intervals by chromosome, reuses decoded coordinates and CIGAR operations, and avoids materializing genome-wide coverage files.
- [mg/events.hpp](mg/events.hpp) — Computes DTUI for the requested annotations. Usage values are packed only after rounding to three decimals. A separate value marks missing observations.
- [mg/main.cpp](mg/main.cpp) — Bounds the number of pending results by the thread count and writes samples in input order. The optional combined mode shares one BAM traversal with the other endpoint calculation.

## Performance and memory

The original DATTSS_main.py ran with one worker. The optimized executable used one thread, HTSlib 1.25 and a tuned libdeflate build. Two runs per program in opposite order on one Xeon Gold 6330 logical CPU used the same 48 indexed BAMs from two regional windows. The measurement includes startup and writing the author-format table. Peak RSS is per process, not the sum across Python workers. Put comma-separated paths on the first line of paths.txt and use a new output directory.

These measurements come from development builds. Unless specified otherwise, elapsed time and peak RSS are medians across runs. A fresh build can differ with the compiler, linked libraries and input. Times are wall-clock seconds. Speedup is baseline time divided by MG time. Peak RSS is in MiB. Negative RSS changes indicate savings.

| Workload | Baseline (s) | MG (s) | Speedup | Baseline RSS | MG RSS | RSS change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DTUI table | 78.584574 | 0.899247 | 87.39× | 35.97 | 3.01 | -91.6% |

## Result agreement and limits

Both runs matched the entire 12-row output byte for byte, including the header, event order and all sample values. No reordering or path normalization was needed. This comparison covers the individual DTUI command only. The shared engine also supports combined processing, which has no single-command upstream baseline.

## Quick start

Run these commands in an environment with the [upstream prerequisites](https://github.com/MikeGong1/MGDATTSS/blob/e2c75247d4b74eba5333e2fd550fd1a93548d194/README.md). Replace example paths with your own.

```bash
git clone --branch mg-optimized https://github.com/MikeGong1/MGDATTSS.git
cd MGDATTSS
make -C mg HTS_PREFIX=/path/to/htslib
mg/rna-ends DTUI --bam-list paths.txt --dt first-exons.txt --threads 1 --out results
```

[Build and usage notes](MG.md) · [Source changes](https://github.com/MikeGong1/MGDATTSS/compare/e2c75247d4b74eba5333e2fd550fd1a93548d194...a25aee2a4f5b27c0bd840e0cbdbe4cde12e3b1da)

## License

The upstream snapshot contains no top-level license file. Consult the original authors for reuse terms covering their files. MITNC applies only to separately licensable original MG contributions, including the new documentation and benchmark commentary. Upstream materials, third-party components, and rights already granted remain governed by their existing terms. See [MIT + NO CLAUDE (MITNC-1.0)](LICENSE-MG.txt) for the exclusion and its scope.

## Citation

Please cite the original method and identify the software revision used in your analysis. For this MG source snapshot, cite [MikeGong1, MGDATTSS (2026), a25aee2a4f5b](https://github.com/MikeGong1/MGDATTSS/tree/a25aee2a4f5b27c0bd840e0cbdbe4cde12e3b1da). [CITATION.cff](CITATION.cff) contains the software citation.

- [Zhao et al. Pan-cancer transcriptome analysis reveals widespread regulation through alternative tandem transcription initiation. Science Advances, 2024](https://doi.org/10.1126/sciadv.adl5606)
