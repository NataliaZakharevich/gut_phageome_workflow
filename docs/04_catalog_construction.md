# 4. Viral Sequence Quality Assessment and Catalog Construction

### 4.1. Viral genome quality assessment

Viral genome quality and completeness were assessed using [CheckV](https://github.com/nick-youngblut/CheckV).

Only sequences classified as Complete, High-quality, or Medium-quality were retained. The corresponding sequences from the original input FASTA were used for subsequent dereplication.

### 4.2. Viral sequence dereplication and catalog construction

Sequences retained after quality assessment were dereplicated using [dRep v3.5.0](https://github.com/MrOlm/drep), with parameters adapted for viral genomes following the recommendations provided by the software developer.

Primary clustering was performed with an ANI threshold of 80% (`-pa 0.80`), followed by secondary clustering using FastANI (`--S_algorithm fastANI`) with a 95% ANI threshold (`-sa 0.95`) and a minimum alignment coverage of 80% (`-nc 0.80`).

Single-linkage clustering was performed using `--clusterAlg single`. Representative sequence selection was configured using the following parameters: `-N50W 0 -sizeW 1`. Genome quality assessment within dRep was disabled using `--ignoreGenomeQuality`, as quality filtering had already been performed using CheckV.

Representative sequences from the resulting clusters were retained to construct a non-redundant viral sequence catalog for subsequent abundance estimation.
