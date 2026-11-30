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

> **Data privacy:** The data describes customer financial behaviour. Raw data is not stored in this repository. Place `train` and `test` in `data/raw/` locally.
