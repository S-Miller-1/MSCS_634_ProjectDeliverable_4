# MSCS 634 — Project Deliverable 4

**Student:** Shawn Miller  
**Course:** Advanced Big Data and Data Mining (MSCS-634-B01)

## Overview

This project brings together my first three data mining deliverables. I used retail transactions to explore sales trends, estimate invoice totals, identify high-value orders, group customers, and find products that are often bought together.

## Dataset and approach

The UCI Online Retail dataset covers December 2010 through December 2011 and contains 541,909 records. After cleaning, the earlier analysis retained 524,878 sales lines across 19,960 invoices. I removed duplicate records, cancellations, and invalid sales values, but retained legitimate large orders and anonymous sales where appropriate.

The consolidated notebook covers exploratory analysis, Ridge and Random Forest regression, Decision Tree and KNN classification, K-Means customer segmentation, and Apriori association rules. Regression and classification use chronological training and testing splits.

## Major findings

The following results are from the original deliverables; the consolidated notebook has not yet been independently rerun.

- The UK accounted for 84.6% of sales, and November 2011 had the highest monthly sales.
- Basic Ridge Regression had the lowest test RMSE (£1,397.21) and highest R² (0.792). Random Forest had the lowest MAE (£129.72).
- The tuned Decision Tree achieved 89.5% accuracy, 0.755 F1 and 0.928 ROC AUC.
- Two customer groups had the best silhouette score (0.432). Their purchasing habits suggest different approaches to retention and reactivation.
- Rosemary and parsley herb markers were associated with thyme markers (94.4% confidence, 1.02% support, 79.52 lift).

The models use information from existing purchases, not information available before an order occurs. Marketing recommendations need further testing before use.

## Project files

- [Consolidated notebook](MSCS_634_ProjectDeliverable_4_Shawn.ipynb)
- [Written report source](documentation/Final_Report.md)
- `notebooks/`: individual analytical notebooks
- `data/`: dataset acquisition and preparation information
- `results/`: evaluation tables
- `figures/`: charts generated when the notebook runs
- `requirements.txt`: Python dependencies

The presentation and recording are submitted separately.

## Running the project

From the repository root, using Python 3.11 on Windows:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

Open the consolidated notebook and run all cells in order. The notebook downloads the original dataset from UCI if it is not already in the data folder. An internet connection is required for the first download.

For a non-interactive execution:

```powershell
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 MSCS_634_ProjectDeliverable_4_Shawn.ipynb
```

## Reference

Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 (CC BY 4.0).
