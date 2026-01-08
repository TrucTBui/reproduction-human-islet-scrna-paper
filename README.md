# Reproduction of Single-Cell Transcriptomics Analysis in Type 2 Diabetes

## Overview

This repository contains a reproduction of key analyses from the paper:

> **Lawlor et al. (2017)**
> [*Single-cell transcriptomes identify human islet cell signatures and reveal cell-type–specific expression changes in type 2 diabetes*](https://genome.cshlp.org/content/27/2/208.long)

The goal of this project is to replicate the main analytical steps and figures using the publicly available bulk and single-cell RNA-seq datasets, and to evaluate the robustness of the original conclusions under a transparent and reproducible workflow.

---

## Project Objective

The objective of this project is to reproduce major findings related to:

* Human pancreatic islet cell-type identification
* Cell-type–specific transcriptional signatures
* Differential gene expression associated with Type 2 Diabetes (T2D)

This is achieved by re-analyzing the original datasets using standard tools and explicitly documented modeling and normalization steps.

---

## Data Sources

Publicly available datasets from the Gene Expression Omnibus (GEO) were used:

* **Bulk RNA-seq (intact islets):**
  [GSE86468](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE86468)
* **Single-cell RNA-seq:**
[GSE86469](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE86469)

Processed RSEM expected count matrices provided by the authors were used as input for all analyses.

---

## Defined Scope

This reproduction focuses on generating the following analyses and visualizations from the original paper:

### 1. Quality Control and Validation

* Correlation between bulk intact islet transcriptomes and ensemble single-cell expression
  *(Figure 1D)*

### 2. Islet Cell Type Identification

* Expression density plots of canonical endocrine and exocrine marker genes
  *(Figure 2A)*
* Marker-based cell type classification using Gaussian Mixture Models

### 3. Unsupervised Clustering

* Dimensionality reduction and visualization using t-SNE
  *(Figure 3A)*
* Hierarchical clustering to assess transcriptional relationships between cell types *(Figure 3B)*

### 4. Cell-Type Signature Gene Identification

* Differential expression analysis using edgeR
* Definition of cell-type–specific signature genes
* Heatmap visualization of signature gene expression across non-diabetic cells
  *(Figure 3C)*

### 5. Disease-Associated Expression Changes

* Differential expression analysis between Type 2 Diabetic (T2D) and Non-Diabetic (ND) donors
* Comparison of log2 fold-changes between single-cell and bulk RNA-seq data
  *(Figure 5C–E, top panels)*

---

## Notes on Reproducibility

* The analyses are performed on pre-filtered datasets provided by the authors; therefore, minor quantitative differences from the original figures are expected.
* Normalization, clustering, and differential expression steps are implemented explicitly and conservatively.
* While the exact numerical results may differ, the qualitative trends and biological conclusions are consistent with the original publication.

---

## Disclaimer

This project is intended for educational and reproducibility purposes only. All data and original findings belong to the respective authors.

---

