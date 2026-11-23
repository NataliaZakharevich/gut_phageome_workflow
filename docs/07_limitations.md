# 7. Limitations and Considerations

**1. Viral sequence prediction**

Despite the use of eight computational tools, viral sequence identification remains prediction-based. Agreement between multiple algorithms increases confidence in the results but does not guarantee the viral origin of every sequence. Moreover, some of the tools rely on similar features, meaning that their predictions cannot be considered fully independent.

**2. Viral sequence boundary determination and catalog construction**

Retaining the longest individually predicted viral region minimizes the potential loss of viral genomic material but may result in the inclusion of adjacent bacterial sequences, particularly when detecting prophages.

Quality assessment using CheckV and subsequent dereplication do not completely eliminate the possibility of retaining incomplete viral sequences or sequences with inaccurately defined boundaries.

**3. Viral sequence abundance estimation**

Abundance estimation based on coverage depth depends on mapping quality, sequencing depth, and sequence similarity among viral genomes.

Applying a breadth of coverage threshold of >0.5 reduces the likelihood of including insufficiently covered sequences but may lead to the exclusion of low-abundance phages.

The use of normalized coverage allows comparisons of relative viral sequence profiles but does not provide information about their absolute abundance.

The workflow can be applied to both bulk shotgun metagenomic and virus-like particle (VLP)-enriched metagenomic datasets. However, differences in sample preparation may affect the composition of detected viral sequences and their estimated abundance. In particular, viral DNA in bulk shotgun metagenomic data may originate from both free viral particles and integrated prophages, whereas VLP enrichment primarily targets DNA from free viral particles. These differences should be considered when interpreting results and comparing datasets obtained using different methods.

**4. Differential ranking**

Songbird differential coefficients reflect relative differences in sequence abundance between the compared groups and are not direct measures of statistical significance.

The choice of a differential coefficient threshold represents a criterion for candidate selection and can be adjusted depending on the research objectives.

**5. Cross-cohort analysis**

Selecting sequences with concordant differential directions across multiple independent cohorts allows the identification of recurring patterns. However, differences between datasets, including sample preparation, sequencing procedures, and sequencing depth, may affect the comparability of results.

The identified sequences should be considered candidates for further investigation rather than experimentally validated markers of the phenotype under study.

Although originally developed for gut metagenomic data, the workflow can be adapted to metagenomic datasets from other ecological niches, with potential adjustments to individual computational steps and parameters.
