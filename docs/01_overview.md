# 1. Overview

## Purpose and scope

This computational workflow was developed to identify putative bacteriophage sequences from shotgun metagenomic data and examine their differential rankings between the sample groups under study across independent cohorts.

The approach integrates multiple viral sequence identification algorithms, viral genome quality assessment, construction of a non-redundant viral sequence catalog, abundance estimation, and cross-cohort differential ranking.

The workflow was originally developed to analyze gut metagenomes from patients with melanoma receiving immune checkpoint inhibitor therapy, with the aim of comparing phage sequence profiles between responders and non-responders. The general framework can also be adapted to other metagenomic studies, including those using virus-like particle (VLP)-enriched samples.

## Workflow outline

The workflow consists of five principal stages:

1. **Metagenomic preprocessing and assembly.** Quality control, read filtering, removal of host-derived reads, and metagenomic assembly.

2. **Viral sequence identification.** Identification of candidate viral sequences using multiple computational tools, followed by integration of their predictions.

3. **Viral genome catalog construction.** Genome quality assessment, sequence filtering, and dereplication to generate a non-redundant viral sequence catalog.

4. **Viral abundance estimation.** Mapping metagenomic reads to the non-redundant viral sequence catalog, estimating the abundance of each sequence in individual samples, and applying coverage-based filtering.

5. **Differential ranking and cross-cohort selection.** Independent differential ranking of viral sequences within each cohort using Songbird, followed by threshold-based candidate selection and identification of sequences showing concordant differential directions across multiple cohorts.

## Input data

The workflow requires:

- Shotgun metagenomic sequencing data (FASTQ).
- Sample metadata specifying sample identifiers, cohort membership, and group assignments for differential ranking.
- An appropriate host reference genome for host-derived read removal, when applicable.

## Expected output

The primary output is a set of non-redundant candidate phage sequences selected based on their Songbird differential rankings and concordant directions across independent cohorts.

These sequences can be used for subsequent biological characterization, including taxonomic classification, bacterial host prediction, and lifestyle analysis.

## Scope of the documentation

This repository provides a step-by-step description of the computational workflow, including software tools, parameters, filtering criteria, and rules for integrating results.

It is intended as methodological documentation rather than a fully automated, executable pipeline.