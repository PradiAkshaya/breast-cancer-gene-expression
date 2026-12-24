# Differential Gene Expression Analysis in Breast Cancer

## Project Overview
This project analyses publicly available gene-expression data to investigate differences between histologically normal breast tissue and ductal carcinoma in situ (DCIS).

## Biological Question
Which gene-expression probes show significant differences between normal breast tissue and DCIS?

## Dataset
- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Accession:** GSE16873
- **Organism:** Homo sapiens
- **Platform:** Affymetrix Human Genome U133A Array (GPL96)
- **Samples analysed:** 12 matched normal and DCIS pairs
- **Total probes:** 22,283

Dataset: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE16873

## Methods
The analysis was performed using Python.

Libraries:
- pandas
- NumPy
- SciPy
- Matplotlib
- statsmodels

Statistical methods:
1. Log2 transformation of expression values.
2. Paired t-test to compare matched samples.
3. Log2 fold-change calculation.
4. Benjamini-Hochberg correction for multiple testing.
5. Significance threshold: adjusted p-value < 0.05.

## Preliminary Results
- Probes tested: 22,283
- Significant probes: 322
- Multiple-testing correction: Benjamini-Hochberg
- Statistical threshold: FDR < 0.05

The results suggest differences in expression between the two tissue groups. These findings are exploratory and require further validation.

## Visualisation
A volcano plot was generated to display the relationship between expression changes and adjusted statistical significance.

## Limitations and Confounders
- The study includes only 12 matched patient pairs.
- The dataset was generated using older microarray technology.
- Probe IDs do not directly identify unique genes.
- The study population consists of patients with ER-positive sporadic breast cancer.
- Tissue composition and technical processing may influence expression measurements.
- Statistical significance does not establish causation.
- Independent validation and further biological annotation are required.

## Conclusion
This project demonstrates a basic differential gene-expression analysis workflow using a real public biological dataset. Paired statistical testing and multiple-testing correction were applied to identify candidate expression differences.

The results should be interpreted cautiously and should not be considered validated biomarkers or evidence of causation.

## Repository Contents
- `Task04_Capstone.ipynb` – Python analysis notebook
- `differential_expression_results.csv` – Complete statistical results
- `significant_probes.csv` – Probes passing the FDR threshold
- `volcano_plot.png` – Differential-expression visualisation

## How to Run
1. Open the notebook using Google Colab.
2. Run the cells sequentially.
3. The notebook downloads the public GEO dataset.
4. Run the analysis and visualisation cells to reproduce the results.

## Data Availability
All expression data were obtained from the publicly available NCBI GEO database, accession GSE16873.
