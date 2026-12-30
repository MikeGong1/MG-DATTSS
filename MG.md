# MG-DATTSS

Add a streaming C++ implementation of DTUI quantification

Build with `make -C mg HTS_PREFIX=/path/to/htslib` using C++17, HTSlib and zlib. Run `mg/rna-ends DTUI --bam-list paths.txt --dt annotation.txt --out output`. Put comma-separated BAM paths on the first line. The same engine can read both annotations in one traversal.

Base revision `e2c75247d4b74eba5333e2fd550fd1a93548d194`
