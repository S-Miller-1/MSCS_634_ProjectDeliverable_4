# MSCS 634 — Project Deliverable 4

**Student:** Shawn Miller  
**Course:** MSCS 634 — Data Mining  
**Topic:** Final Insights, Recommendations, and Presentation

## Project Overview

This project brings together the work completed in my first three data mining deliverables. I used online retail transactions to explore sales trends, estimate invoice totals, identify high-value orders, group customers by purchasing behavior, and find products that customers frequently purchase together. The goal is to explain how these findings could help a retail business make better decisions while recognizing the limitations of the data and models.

## Dataset

The UCI Online Retail dataset contains 541,909 records and eight columns from a UK-based online retailer between December 2010 and December 2011. My earlier data preparation work retained 524,878 sales records after cleaning. I chose this dataset because it supports several types of data mining using the same source of information.

## Project Approach

- Data preparation and exploratory analysis: examine missing values, duplicates, cancellations, unusual orders, and sales patterns.
- Regression: compare Ridge Regression and Random Forest Regression for estimating invoice totals.
- Classification: compare Decision Tree and K-Nearest Neighbors models for identifying high-value orders.
- Customer segmentation: use K-Means clustering with recency, frequency, and monetary features.
- Association rule mining: use Apriori to identify products purchased together.
- Final analysis: evaluate the findings, discuss ethical concerns, and develop practical business recommendations.

The invoice-level models use information from known purchases. They are not forecasts of spending before an order occurs.

## Planned Project Files

| Path | Purpose |
| --- | --- |
| `MSCS_634_ProjectDeliverable_4_Shawn.ipynb` | Consolidated analysis and modeling notebook |
| `data/` | Dataset files |
| `figures/` | Analysis and model evaluation charts |
| `results/` | Cleaning and evaluation results |
| `documentation/` | Final written report, slides, and presentation materials |
| `requirements.txt` | Python dependencies |

The final notebook, results, and presentation materials will be added as the project is completed.

## Environment Setup

Python 3.11 is the proposed development environment. From the repository directory in Windows PowerShell, run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

Once the consolidated notebook and datasets are available, open the notebook and run its cells in order. Final execution instructions and verified results will be added after validation.

## Previous Deliverables

- [Deliverable 1 — Data Collection, Cleaning, and Exploration](https://github.com/S-Miller-1/S-Miller-1-MSCS_634_ProjectDeliverable_1)
- [Deliverable 2 — Regression Modeling and Performance Evaluation](https://github.com/S-Miller-1/MSCS_634_ProjectDeliverable_2)
- [Deliverable 3 — Classification, Clustering, and Association Rules](https://github.com/S-Miller-1/MSCS_634_ProjectDeliverable_3)

## Dataset Reference

Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

The dataset is licensed under CC BY 4.0.
