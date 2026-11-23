# 5. Viral Abundance Estimation

### 5.1. Read mapping and abundance estimation

Quality-filtered, host-depleted metagenomic reads from each sample were mapped to the non-redundant viral sequence catalog using [HISAT2 v2.2.1](https://github.com/DaehwanKimLab/hisat2).

The resulting alignments were analyzed using [inStrain v1.9.0](https://github.com/MrOlm/inStrain) to estimate the mean depth and breadth of coverage for each viral sequence in individual metagenomic samples.

### 5.2. Coverage-based filtering and abundance matrix construction

Viral sequences with a breadth of coverage ≤0.5 were excluded from the corresponding samples. An abundance matrix was constructed using the coverage values of the retained sequences.

Coverage values were normalized within each sample to obtain coverage-based relative abundances, which were used for subsequent differential ranking analysis.
