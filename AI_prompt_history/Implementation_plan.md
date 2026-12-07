## Implementation Plan

## Project Question
Determine whether gene-expression changes associated with dilated cardiomyopathy are reproducible across two independent human left-ventricle RNA-seq datasets.
## Datasets
GSE141910: discovery cohort.
GSE116250: validation cohort.
Both datasets contain DCM and non-failing human left-ventricle samples.
## Planned Workflow
Download processed gene-level RNA-seq count matrices and sample metadata from GEO. 

Match sample identifiers between metadata and count matrices. 

Restrict each dataset to DCM and non-failing samples. 

Perform basic quality-control checks, including: missing values, library sizes, sample-group counts, PCA
Remove lowly expressed genes.

Analyze each dataset independently using DESeq2.

Define the discovery DCM signature using: adjusted p-value < 0.05; |log2 fold change| > 0.5

Match discovery genes to the validation cohort.

Assess reproducibility using: direction of effect; Pearson correlation of log2 fold changes; number of genes meeting significance criteria in validation

Generate a cross-study log2 fold-change scatter plot as the main display item.

Annotate strongly replicated genes using an NCBI gene annotation table.

Interpret biological and technical reasons for agreement or disagreement between cohorts.
## Expected Output
The primary result will be a cross-study comparison showing whether DCM-associated expression changes are reproducible between the two cohorts.
The main figure will be a scatter plot comparing log2 fold changes between GSE141910 and GSE116250.
## Reproducibility Plan
The project repository will include:

README.md

analysis notebook

final figures

summary result tables

AI documentation

Large GEO count matrices will not be stored in GitHub. The README will provide instructions for obtaining them from GEO.

## Human Responsibility

The student is responsible for reviewing the workflow, running the analysis, checking results, major debugging and making final scientific interpretations.
