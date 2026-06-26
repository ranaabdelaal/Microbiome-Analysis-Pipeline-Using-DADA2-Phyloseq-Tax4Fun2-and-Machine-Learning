# Microbiome-Analysis-Pipeline-Using-DADA2-Phyloseq-Tax4Fun2-and-Machine-Learning
End-to-end R pipeline for 16S rRNA amplicon sequencing analysis. Processes paired-end FASTQ files into ASVs, performs taxonomic, ecological, and functional analyses, and builds a Random Forest classifier. Developed for a melanoma immunotherapy microbiome dataset but adaptable to other 16S datasets.
# Microbiome Analysis Pipeline Using DADA2, Phyloseq, Tax4Fun2, and Machine Learning

## Overview

This repository contains an end-to-end R pipeline for the analysis of 16S rRNA amplicon sequencing data. The workflow processes raw paired-end FASTQ files into high-quality amplicon sequence variants (ASVs), performs taxonomic and ecological analyses, predicts microbial functional profiles, and builds a Random Forest classifier to distinguish clinical response groups.

The pipeline was developed for a melanoma microbiome dataset comparing **Responders** and **Non-Responders** to immunotherapy, but can be adapted to other 16S microbiome datasets with minimal modifications.

---

## Workflow

The pipeline includes:

* Quality assessment of paired-end FASTQ files
* Read filtering and trimming using DADA2
* Error learning and sequence denoising
* Paired-end read merging
* Chimera removal
* Construction of an ASV table
* Taxonomic assignment
* Creation of a phyloseq object
* Rarefaction and normalization
* Alpha diversity analysis (Chao1 and Shannon)
* Beta diversity analysis (Jaccard and Bray–Curtis)
* PCoA visualization
* PERMANOVA statistical testing
* Differential abundance analysis using ANCOM-BC2
* Functional prediction using Tax4Fun2
* Export of functional profiles for STAMP
* Correlation analysis between significant ASVs and predicted functions
* Bray–Curtis distance heatmap
* Random Forest classification using differentially abundant ASVs
* Variable importance analysis

---

## Packages Used

Major R packages include:

* dada2
* phyloseq
* ANCOMBC
* microbiome
* vegan
* pairwiseAdonis
* Tax4Fun2 (themetagenomics)
* randomForest
* caret
* ggplot2
* pheatmap
* Hmisc
* Biostrings
* tidyverse

Additional packages are listed within the script.

---

## Input Files

The pipeline requires:

* Paired-end FASTQ files
* Sample metadata
* Taxonomy table (or a compatible taxonomy reference database)
* Phyloseq object (optional if generated within the workflow)
* Tax4Fun2 reference database

---

## Output

The pipeline generates:

* ASV abundance table
* Taxonomic assignments
* Rarefied phyloseq object
* Alpha diversity plots
* Beta diversity PCoA plots
* PERMANOVA results
* Differentially abundant taxa
* Functional prediction tables
* STAMP-compatible functional tables
* ASV–function correlation analysis
* Bray–Curtis clustering heatmap
* Random Forest model performance
* Feature importance plot

---

## Requirements

* R (version 4.x or later recommended)
* Bioconductor
* Required CRAN and Bioconductor packages
* Tax4Fun2 reference database
* Adequate memory for processing sequencing datasets

---

## Notes

Some file paths in the script are dataset-specific and should be modified before running the pipeline on another dataset.

The workflow is designed for ASV-based analysis using DADA2 but can be adapted to similar microbiome studies with appropriate input data.

---

## Citation

If you use or adapt this pipeline in your research, please cite the original software packages, including DADA2, phyloseq, ANCOM-BC2, Tax4Fun2, and caret.
