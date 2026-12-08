## AI Prompt History

## Project
BIOM 5350 Final Project: Cross-study reproducibility analysis of dilated cardiomyopathy gene expression
## AI Tool
ChatGPT
## Purpose of AI Use
AI was used primarily for brainstorming, organization, partial debugging and presentation support. The computational analysis, coding workflow, statistical decisions, execution, main debugging and interpretation were completed independently by the student.
## Representative AI Interactions
## 1. Brainstorming project presentation
### Prompt:
What is a clear way to describe a project comparing gene-expression changes between two independent DCM RNA-seq cohorts?
### AI assistance:
Suggested framing the project around cross-study reproducibility and using one cohort as discovery and the second as validation.
## 2. Organizing the final report
### Prompt:
How should I organize a short three-page final-project report?
### AI assistance:
Suggested organizing the report into Introduction/Rationale, Methods, Results/Interpretation, a main figure, and References.
## 3. Debugging an incorrect comparison
### Prompt:
My first cross-study comparison gives 98.4% direction agreement, but many discovery genes are missing. Is this correct?
AI assistance:
Identified that the validation table had been restricted too early, which caused many discovery genes to be omitted from the comparison.
### Human action:
I deleted the incorrect comparison cells and rebuilt the comparison using the full validation DESeq2 result table before calculating reproducibility.
### Correct result:
3,667 discovery genes were testable in validation, and 3,300 showed the same direction of effect, corresponding to approximately 90.0% directional agreement.
## 4. Choosing the primary display item
### Prompt:
Would a cross-study log2 fold-change scatter plot or volcano plot be a better main figure?
### AI assistance:
Suggested using the cross-study scatter plot because it directly communicates agreement between the two cohorts.
## 5. GitHub repository organization
### Prompt:
What folders and files should I include in a reproducible GitHub repository for a computational biology final project?
### AI assistance:
Suggested organizing the repository with a README, analysis notebook, figures/, results/, and AI documentation folders.
## 6. README formatting
### Prompt:
What information should be included in a GitHub README for this project?
### AI assistance:
Suggested including the biological question, data sources, analysis workflow, packages, reproducibility instructions, main results, and repository structure.
## 7. Markdown and GitHub formatting
### Prompt:
How do I make titles, section headings, and folders in a GitHub README?
### AI assistance:
Provided guidance on Markdown heading syntax and basic GitHub repository organization.
## 8. Wording and editing
### Prompt:
Can you help make my description of the project more concise and clear?
### AI assistance:
Provided wording suggestions while preserving the student's scientific content and conclusions.
## Summary
AI was used for:
brainstorming project framing

organizing the final report

selecting how to present results

Partial debugging

structuring the GitHub repository

formatting the README

improving clarity and wording

The student independently completed the data processing, statistical analysis, coding, major debugging, validation, and scientific interpretation.
