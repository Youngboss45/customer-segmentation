# Customer Segmentation Analysis
**RFM modelling and K-Means clustering on the Online Retail II dataset**

![Dashboard](segmentation_dashboard.png)

## Overview
End-to-end customer segmentation project using two years of UK e-commerce transactions (Dec 2009 – Dec 2011). Customers are scored on Recency, Frequency, and Monetary value, assigned to named segments, and compared against data-driven K-Means clusters. Each segment receives a tailored marketing action plan.

## Dataset
[Online Retail II — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

Download `online_retail_II.xlsx` and place it in the project root before running Phase 1.

## Project structure

| Notebook | Phase | Description |
|---|---|---|
| `phase1_data_loading_cleaning_v2.ipynb` | 1 | Load both sheets, audit and clean the data, save `online_retail_clean.csv` |
| `phase2_eda.ipynb` | 2 | Revenue trends, top products, country breakdown, seasonal patterns |
| `phase3_rfm.ipynb` | 3 | Compute RFM metrics, score into quintiles, assign 10 named segments |
| `phase4_clustering.ipynb` | 4 | K-Means clustering with elbow + silhouette selection, PCA visualisation |
| `phase5_insights.ipynb` | 5 | Executive summary, marketing action plan, dashboard export |

## Outputs

| File | Description |
|---|---|
| `rfm_segments.csv` | One row per customer with R/F/M scores and segment label |
| `rfm_clustered.csv` | Same as above plus K-Means cluster assignment |
| `segment_action_plan.csv` | Priority, goal, channel, and KPI per segment |
| `segmentation_dashboard.png` | Four-panel summary chart |

## Key findings
- A small share of customers (Champions + Loyal) drives the majority of revenue — targeted retention beats blanket campaigns
- At Risk and Can't Lose Them segments represent significant at-risk revenue and are the highest-ROI win-back targets
- Clear Q4 seasonal peak — campaigns and inventory should be planned 6 weeks ahead
- K-Means clusters align closely with rule-based segments, validating both approaches

## Setup

```bash
pip install -r requirements.txt
```

Run notebooks in order: Phase 1 → 2 → 3 → 4 → 5.

## Tools
Python · pandas · scikit-learn · matplotlib · Jupyter
