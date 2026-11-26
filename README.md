# SWYNEX Task 3 — Visualization and Interpretation

This repository contains my work for Task 3 of the SWYNEX Technologies Bioinformatics Internship.

## Dataset

I used the public GSE19804 lung cancer gene expression dataset from the NCBI Gene Expression Omnibus (GEO).

The dataset contains 120 samples from 60 patients, with matched tumor and non-tumor tissue samples. It includes expression measurements for 54,675 microarray probe sets.

Dataset: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE19804

## Visualizations

I created three graphs using Python:

1. **Expression boxplot** — Compares overall expression distributions in four matched patient pairs.
2. **PCA plot** — Shows the main patterns of variation across all 120 samples using the 1,000 most variable probe sets.
3. **Heatmap** — Shows relative expression patterns for 20 variable probe sets in six matched patient pairs.

## Main Findings

The boxplots show similar overall expression distributions in the selected samples. The PCA plot shows some separation between tumor and non-tumor samples, although there is overlap. The heatmap shows differences in expression patterns across the selected patient pairs.

These visualizations help explore the data, but they do not establish statistically significant expression differences or identify reliable cancer biomarkers.

## Files

- `Task3_GSE19804.ipynb` — Python analysis notebook
- `expression_boxplot.png` — Expression distribution plot
- `pca_samples.png` — PCA plot
- `expression_heatmap.png` — Heatmap

## Tools

Python, Pandas, NumPy, Matplotlib, Scikit-learn and Google Colab.

## How to Run

Open `Task3_GSE19804.ipynb` in Google Colab and run the cells in order. An internet connection is required to download the expression data and sample information.

The notebook generates and saves the three figures as PNG files.
