# Bank Customer Churn Analysis

[Español](README_ES.md)

> **Status: in progress.**

Python notebook that analyzes which customer segments concentrate the highest balance loss due to churn, to decide where retention efforts should be focused.

## Question
Which customer segments account for the highest balance loss due to churn, and where should retention efforts be focused?

## What it does
- Loads the dataset and drops the identifier columns (`RowNumber`, `CustomerId`, `Surname`)
- Counts active, inactive and churned customers
- Segment customers by age group and estimated salary group
## Planned
- Compare churn rate, customers lost and balance lost per segment, always showing the segment size
- Document that `Complain` is almost identical to `Exited` and exclude it from the analysis

## Dataset
`Customer-Churn-Records.csv` from Kaggle (10,000 customers). The data looks synthetic, so conclusions do not generalize to a real bank. The file is not included in this repo: download it and place it in a `data/` folder.

## Libraries
`pandas`

## How to run
1. Requires Python 3.12+
2. `pip install -r requirements.txt`
3. Download the dataset and save it as `data/Customer-Churn-Records.csv`
4. Open `Bank_Churn.ipynb` in Jupyter
5. Run all cells