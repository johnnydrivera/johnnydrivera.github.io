
---
layout: default
title: OM 620 — Inventory Management and Safety Stock Analysis
---
# OM 620 — Inventory Management and Safety Stock Analysis

## Project Overview

This project was completed as part of OM 620 and focuses on inventory data preparation, exploratory data analysis, and safety stock estimation.

The original assignments were completed collaboratively and subsequently consolidated into an individual GitHub repository for the e-portfolio milestone.

The project demonstrates how historical transaction data and statistical methods can support inventory planning and decision-making.

## Assignment 1 — Data Inspection and Preparation

The first assignment focused on understanding and preparing historical transaction and product metadata.

Key accomplishments included:

- Standardizing column names and examining missing values.
- Investigating unusual lead times, negative unit prices, and negative order quantities.
- Identifying 612 unique SKUs, 19 known manufacturing sites, and 54 known divisions in the analyzed subset.
- Preparing data for subsequent inventory analysis.

## Assignment 2 — Safety Stock Analysis

The second assignment focused on estimating safety stock requirements for Make-to-Stock (MTS) products.

Using Python, the group calculated descriptive statistics and estimated safety stock at **75%, 90%, and 95% service levels**.

### Key Findings

The analysis included **482 unique MTS SKUs**.

At the 95% service level:

| Metric                       | Result       |
| ---------------------------- | ------------ |
| Highest safety stock         | 372.58 units |
| SKU with highest requirement | 53767219     |
| Lowest safety stock          | 52.37 units  |
| SKU with lowest requirement  | 9BC2A5C4     |
| Average safety stock         | 141.61 units |

These findings demonstrate how variations in historical demand and lead times influence inventory requirements.

## Tools and Skills

**Tools:** Python, Jupyter Notebook, Pandas, NumPy, SciPy, Git, and GitHub.

**Skills demonstrated:** Data cleaning, exploratory data analysis, statistical analysis, SKU-level aggregation, inventory management, and safety stock estimation.

## Project Repository

The repository includes the original datasets, a combined Jupyter notebook containing Assignments 1 and 2, and a README documenting the analysis.

[View OM 620 Assignments on GitHub](https://github.com/johnnydrivera/OM620Assignments)
