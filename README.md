# MG-DATTSS

Single-core comparison with DATTSS e2c7524 on 48 regional BAM files.

| Workload | Speedup | Peak RSS vs. baseline |
| --- | ---: | ---: |
| DTUI table | 87.39× | 91.6% lower |

The header and all 12 event rows matched byte for byte.

## Quick start

Download the Linux x86-64 archive and its SHA-256 file from [v1.0.0](https://github.com/MikeGong1/MG-DATTSS/releases/tag/v1.0.0). Run these commands in the download directory, replacing the example inputs with your own.

```bash
sha256sum -c MG-DATTSS-v1.0.0-linux-x86_64.tar.gz.sha256
tar -xzf MG-DATTSS-v1.0.0-linux-x86_64.tar.gz
export PATH="$PWD/MG-DATTSS-v1.0.0-linux-x86_64/bin:$PATH"
rna-ends DTUI --bam-list paths.txt --dt first-exons.txt --threads 1 --out results
```

Put comma-separated paths to indexed BAMs on the first line of paths.txt. Supply the first-exon annotation and a new output directory. [Upstream documentation](https://github.com/ZhaozzReal/DATTSS).

## Citation and license

Cite [MikeGong1, MG-DATTSS v1.0.0](https://github.com/MikeGong1/MG-DATTSS/releases/tag/v1.0.0) and the original research listed in [CITATION.cff](CITATION.cff).

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE-MG.txt) covers separately licensable original MG contributions. Upstream and third-party licenses remain in effect.
