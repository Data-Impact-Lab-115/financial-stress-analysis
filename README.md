# Predicting 30-Day Liquidity Stress from Mobile Money Behaviour

## Overview
This project develops an end-to-end machine learning solution that uses mobile money customer data to predict **liquidity stress** in the next 30 days (`liquidity_stress_next_30d`). It explores customer profiles and six months of transaction behaviour, including paybill payments, cash withdrawals, deposits and daily balances, for 40,000 labelled customers. Only 15% of customers are stressed, so models are judged by PR-AUC, ROC-AUC and F1 instead of accuracy.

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
| Other transactions (M1 to M6) | Deposits, money received, transfers from bank, mobile money sends |
| **Target** | liquidity_stress_next_30d: 1 = liquidity stress, 0 = no liquidity stress |

M1 is the most recent month and M6 the oldest. Files: `train`, `test`, and `data_dictionary`.

## Results at a glance
| Item | Result |
|---|---|
| Best model | LightGBM on engineered features |
| Validation ROC-AUC | 0.890 |
| Validation PR-AUC | 0.643 (random guess = 0.15) |
| Precision / recall / F1 | 0.548 / 0.666 / 0.601 (threshold 0.555) |
| Stressed customers caught | 799 of 1,200 |
| Test predictions | `outputs/test_predictions.csv` (30,000 customers) |

### Model comparison (cross-validated PR-AUC)
| Model | Raw features | Engineered features |
|---|---|---|
| Logistic Regression | 0.478 | 0.509 |
| Random Forest | 0.496 | 0.575 |
| XGBoost | 0.579 | 0.626 |
| LightGBM | 0.625 | 0.658 |

![Model comparison](reports/figures/model_comparison.png)

## Key Findings
- Raw columns are weak signals (correlation at most 0.085). Engineered features describing change across months are much stronger.
- A recent deposit drought is the clearest warning sign: the stress rate rises from 10.4% (no zero-deposit months among the three most recent months, m1-m3) to 37.2% (three zero-deposit months).
- Stressed customers' recent months (m1-m3) look worse than their older months (m4-m6): average balance falls from about 20,000 to about 14,000, and median deposits drop to almost zero.
- Feature engineering improved every model. LightGBM was best. Tuning added little (0.658 to 0.663).
- The top drivers are the fall in balance and deposits between the older and recent months, money received, net cash flow and balance volatility.
- Segment is the only demographic with a clear effect (HVC about 19%, LVC about 17%, MVC about 12.5%).

![Deposit drought](reports/figures/deposit_drought_stress_rate.png)
![SHAP summary](reports/figures/shap_summary.png)

## Business Recommendations
1. Use the model as an early-warning list, reviewing the highest-probability customers first.
2. Watch for deposit gaps in the last three months, such as no deposits for three months in a row.
3. Track recent falls in balance and deposits, not only levels.
4. Pilot an intervention on flagged customers and compare with a similar unflagged group.
5. Set the cut-off based on the cost of outreach versus the cost of a missed customer.

## Limitations
Findings describe patterns, not causes. Phase 5 scalers were fitted on the full training set before cross-validation (a small simplification). Final scores come from one validation split of 8,000 customers.

## Project structure
```
financial-stress-analysis/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/                  # train and test files (not tracked)
│   ├── processed/            # cleaned data (not tracked)
│   ├── external/             # extra datasets, if any
│   ├── data_dictionary.csv
│   └── README.md
├── notebooks/                # financial_stress_solution.ipynb
├── outputs/                  # model_comparison.csv, test_predictions.csv
├── src/                      # reusable Python code
├── reports/
│   └── figures/              # charts for the final report
└── docs/
    └── project_description.docx
```

> **Data privacy:** The data describes customer financial behaviour. Raw data is not stored in this repository. Place `train` and `test` in `data/raw/` locally.

## How to run
```bash
python -m venv .venv
source .venv/Scripts/activate      # Git Bash on Windows (macOS/Linux: .venv/bin/activate)
pip install -r requirements.txt
```
Put `train.csv` and `test.csv` in `data/raw/`, then open `notebooks/financial_stress_solution.ipynb` and choose **Restart → Run All**.

## Project Roadmap
- [x] Phase 1: Repo setup and notebook skeleton
- [x] Phase 2: Data inspection and EDA
- [x] Phase 3: Preprocessing pipeline
- [x] Phase 4: Feature engineering
- [x] Phase 5: Baseline and multi-model comparison
- [x] Phase 6: Tuning, interpretation and test predictions
- [x] Phase 7: Conclusions and documentation