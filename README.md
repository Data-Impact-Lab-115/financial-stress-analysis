## Overview
This project develops an end-to-end machine learning solution that uses mobile money customer data to predict **liquidity stress**. It explores customer profiles and six months of transaction behaviour, including paybill payments, cash withdrawals, and daily balances, and builds models to classify whether a customer snapshot shows liquidity stress.

## Goals
- Explore customer behaviour and identify patterns linked to liquidity stress
- Clean and preprocess the data and engineer features from the monthly transaction history
- Build, compare, and optimize binary classification models
- Interpret results and recommend ways to flag customers at risk

## Data
The dataset contains one snapshot per customer.

| Group | Features |
|---|---|
| Identifier | Unique row ID (used for submission matching only, not as a feature) |
| Customer profile | Age, gender, region, smartphone use, business segment, earning pattern |
| Revenue and activity | Average revenue per user (ARPU), share of days with mobile money activity in the last 90 days |
| Paybill behaviour (M1 to M6) | Per month: number of transactions, total value, largest transaction, unique paybill companies |
| Cash withdrawals (M1 to M6) | Per month: number of transactions, total value, largest transaction, unique agents |
| Daily balance (M1 to M6) | Average daily mobile money balance per month |
| **Target** | `[exact column name]`: 1 = liquidity stress, 0 = no liquidity stress |

M1 is the most recent month and M6 the oldest. Files: `train`, `test`, and `data_dictionary`.

## Project structure
```
climate-risk-health-prediction/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/                  # train and test files (not tracked)
│   ├── processed/            # cleaned data (not tracked)
│   ├── external/             # extra datasets, if any
│   ├── data_dictionary.csv
│   ├── downloaded_climate_features_data_dictionary.csv
│   └── README.md
├── notebooks/                # analysis and modelling notebooks
├── src/                      # reusable Python code
├── reports/
│   └── figures/              # charts for the final report
└── docs/
    └── project_description.docx
```

> **Data privacy:** The data describes customer financial behaviour. Raw data is not stored in this repository. Place `train` and `test` in `data/raw/` locally.

## Project Overview
This project builds an end-to-end machine learning pipeline to predict
`liquidity_stress_next_30d`, i.e. whether a mobile money customer will experience
financial/liquidity stress in the next 30 days. It uses 6 months (`m1`-`m6`) of
telecom and mobile money behaviour: demographics, paybill activity, withdrawals
and daily average balances.

## Setup
```bash
python -m venv .venv
source .venv/Scripts/activate      # Git Bash on Windows (macOS/Linux: .venv/bin/activate)
pip install -r requirements.txt
```
Then open `notebooks/financial_stress_solution.ipynb`.

## Project Roadmap
- [x] Phase 1: Repo setup & notebook skeleton
- [ ] Phase 2: Data inspection & EDA
- [ ] Phase 3: Cleaning & preprocessing pipeline
- [ ] Phase 4: Domain feature engineering
- [ ] Phase 5: Baseline & multi-model comparison
- [ ] Phase 6: Hyperparameter tuning, interpretation & test predictions
- [ ] Phase 7: Final conclusions, recommendations & documentation

## Key Findings
*To be completed in Phase 7.*

## Business Recommendations
*To be completed in Phase 7.*
