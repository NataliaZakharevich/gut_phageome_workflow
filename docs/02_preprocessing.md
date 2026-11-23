# 2. Input Data and Preprocessing

### 2.1. Input metagenomic data

The workflow accepts raw metagenomic sequencing reads in FASTQ format, together with sample-level metadata required for downstream differential ranking and cross-cohort comparisons.

At a minimum, the metadata should include sample identifiers, cohort membership, and group assignments.

The workflow is applicable to both bulk shotgun metagenomic and virus-like particle (VLP)-enriched metagenomic datasets.

The workflow was developed and implemented using Illumina paired-end sequencing data. However, paired-end reads are not strictly required, and the sequencing layout should be considered when configuring individual tools and their parameters. The general framework is also expected to be adaptable to long-read sequencing data, including Oxford Nanopore Technologies, although this application has not been evaluated and would require adjustments to certain computational steps.

### 2.2. Quality control and read preprocessing

The quality of raw sequencing reads was assessed using [FastQC v0.12.1](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

Read trimming and quality filtering were performed using [fastp v0.23.4](https://github.com/OpenGene/fastp). Reads were filtered using the `--average_qual 30` parameter, and also with the following parameters: `--detect_adapter_for_pe --overrepresentation_analysis --correction --dup_calc_accuracy 6`.

The resulting quality-filtered reads were used for subsequent host-derived read removal.

### 2.3. Host-derived read removal

Host-derived reads were removed by aligning quality-filtered reads to the human reference genome (GRCh38) using [HISAT2 v2.2.1](https://github.com/DaehwanKimLab/hisat2) with the `--very-sensitive` parameter.

Read pairs in which both mates remained unmapped to the human reference genome were retained for subsequent metagenomic assembly.

### 2.4. Output data

Quality-filtered paired-end reads, with human-derived reads removed, were used as input for subsequent metagenomic assembly.
