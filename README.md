# Integrating spatial transcriptomics and Mendelian randomization identifies candidate molecular regulators of endometrial cancer progression

## Overview
This repository contains the original code used for the bioinformatics analysis in our study on endometrial cancer (EC). We developed an integrative multi-omics framework to identify key pathogenic driver genes and elucidate the mechanisms underlying EC heterogeneity. 

## Key Analytical Pipelines
The code provided in this repository covers the following major bioinformatic analyses:
*   **Single-Cell RNA Sequencing (scRNA-seq):** Analysis of EC cellular subpopulations to identify a highly stem-like malignant epithelial subpopulation (MM0). The pipeline includes trajectory reconstruction using Monocle, stemness evaluation via CytoTRACE, and pathway enrichment using irGSEA.
*   **Spatial Transcriptomics:** Deconvolution of spatial transcriptomic data using RCTD, mapping of intercellular interactions via MISTy, and spatial trajectory inference using stLearn. This analysis highlights enhanced JAK-STAT and hypoxia-related pathway activity within the spatial tumor microenvironment.
*   **Mendelian Randomization (MR):** Integration of cis-eQTL data, EC GWAS summary statistics, and colocalization evidence to prioritize candidate driver genes.
*   **Tumor Immune Microenvironment (TIME):** Profiling using the CIBERSORT algorithm to deconvolve bulk expression profiles into relative proportions of 22 distinct immune infiltrating cell phenotypes.

## Main Findings
*   Our integrative analysis prioritized three candidate genes associated with EC risk: DNAJA4, HSPA6, and LMNA.
*   The findings provide a multi-omics framework for linking malignant epithelial heterogeneity and spatial tumor biology with genetically supported candidate drivers of endometrial cancer.

## Citation
If you use the code or data in this repository, please cite our paper:

> Jianan Zhao, Xiaonan Liu, Huiyang Zhao, et al. "Integrating spatial transcriptomics and Mendelian randomization identifies candidate molecular regulators of endometrial cancer progression." *Cells* (2026). [Status: Under Review] 
*(注：等你的文章正式发表出刊后，你可以把这里的状态替换为正式的 DOI 链接)*
