# 6. Differential Ranking and Cross-Cohort Association Analysis

### 6.1. Differential ranking using Songbird

Differential ranking of viral sequences was performed independently for each cohort using [Songbird v1.0.4](https://github.com/biocore/songbird) within QIIME 2.

The normalized abundance matrix and corresponding sample metadata were used to compare treatment responders (R) and non-responders (NR) using the formula `--p-formula "response"`, with NR as the reference group.

Songbird was run with the following parameters: `--p-epochs 10000`, `--p-differential-prior 0.5`, `--p-min-sample-count 1`, `--p-min-feature-count 0`, and `--p-summary-interval 1`.

The resulting `response[T.R]` coefficients were used to rank viral sequences according to their relative differential associations with treatment response.

### 6.2. Selection of candidate viral sequences

Within each cohort, viral sequences with absolute Songbird differential coefficients (`response[T.R]`) >0.3 were selected for subsequent cross-cohort analysis.

This threshold was consistent with the criterion previously applied in bacterial gut microbiome studies of melanoma immunotherapy response ([Gut Microbes, 2026](https://doi.org/10.1080/19490976.2026.2681788)).

### 6.3. Cross-cohort integration

Viral sequences selected within each cohort were compared to identify those shared among the selected candidates across multiple independent cohorts.

Sequences were retained in the final candidate set if they met the differential coefficient threshold in at least two independent cohorts and exhibited concordant directions of differential ranking (positive or negative).

The resulting set of candidate viral sequences was used for subsequent biological characterization.
