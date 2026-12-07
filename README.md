# Biom5350-geo-final-project
Cross-study reproducibility analysis of dilated cardiomyopathy gene expression
## Project Question
Are gene expression changes associated with dilated cardiomyopathy (DCM) reproducible across two independent human left ventricle RNA-seq cohorts?
The analysis uses GSE141910 as a discovery cohort and GSE116250 as an independent validation cohort. The main goal is to compare DCM versus non-failing differential expression patterns across the two studies and determine whether the direction and magnitude of gene expression changes are reproducible.
## Datasets
Two publicly available GEO RNA-seq datasets were used:
GSE141910: Discovery cohort; Human left ventricle RNA-seq; Final analysis included 161 DCM and 161 non-failing samples
GSE116250: Validation cohort; Human left ventricle RNA-seq; Final analysis included 37 DCM and 14 non-failing samples.
NCBI generated gene level raw count matrices and GEO series metadata were used. Gene annotation was obtained from the NCBI GRCh38.p13 human annotation table.
Large count matrices are not stored in this repository and should be downloaded from the corresponding GEO accession pages before running the notebook.
## Analysis Workflow
The analysis was performed independently for each cohort.
1: Load raw count matrices and GEO metadata.
2: Match expression samples to metadata.
3: Restrict samples to DCM and non-failing controls.
4: Check missing values and library size distributions.
5: Filter lowly expressed genes.
6: Construct DESeq2 datasets.
7: Perform normalization and differential expression analysis.
8: Use PCA to examine sample level expression patterns.
9: Define the discovery DCM signature using: adjusted p-value < 0.05; absolute log2 fold change > 0.5.
10: Match discovery genes to the validation cohort.
11: Compare direction and magnitude of log2 fold changes between studies.
12: Calculate directional agreement and Pearson correlation.
13: Identify genes that are significant and directionally concordant in both cohorts.
14: Annotate replicated genes with gene symbols and descriptions.
The two count matrices were analyzed separately rather than directly combining raw counts across studies.
## Packages
The main R packages used were: DESeq2; ggplot2; dplyr. Base R functions were also used for data import, filtering, metadata parsing, and summary statistics.
## How To Reproduce The Analysis
1: Download the NCBI generated raw count matrices and GEO series metadata for: GSE141910 and GSE 116250.
2: Download the NCBI human GRCh38.p13 annotation table.
3: Place the downloaded files in the same working directory as the notebook.
4: Open - BIOM5350_FinalProject.ipynb
5: Run the notebook sequentially from the first cell to the last cell.
The notebook performs data loading, metadata processing, quality control, differential expression analysis, cross-study validation, visualization, and gene annotation.
## Main Results
Using an adjusted p-value < 0.05 and |log2FC| > 0.5: 5197 genes were identified in the GSE141910 discovery cohort; 3667 discovery signature genes were available for comparison in GSE116250; 3300 of these genes showed the same direction of effect across the two studies; Directional agreement was approximately 90%; Cross-study log2 fold changes were strongly correlated - Pearson r = 0.786; 1877 genes were both directionally concordant and significant in the validation cohort.
The main display item is a cross-study log2 fold change scatter plot comparing DCM associated expression changes between GSE141910 and GSE116250.
## Folder Structure
BIOM5350_FinalProject.ipynb: Complete analysis notebook
Figures: Final cross-study reproducibility figure
Results: Summary tables including replicated genes
README.md: Project overview and reproducibility instructions.
## Author
Xinyu(Felicia) Wen - BIOM 5350 Final Project
