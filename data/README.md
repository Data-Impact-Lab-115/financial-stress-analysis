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
EOF

## How to get the data

The dataset was provided for the Capstone Project (The Incubator Hub, DSA 2.0). The raw data files are **not stored in this repository**. 

1. Download the project folder from the course materials.
2. Unzip it if it arrives as a `.zip` file.
3. Copy the files into the repository as shown below.
4. Rename them if needed so the names match exactly.

| File to download | Save it as | Folder |
|---|---|---|
| Train | `train.csv` | `data/raw/` |
| Test | `test.csv` | `data/raw/` |
| data_dictionary | `data_dictionary.csv` | `data/` (already in the repo) |

When you're done, your folders should look like this:

```
data/
├── raw/
│   ├── train.csv
│   └── test.csv
├── processed/
├── external/
├── data_dictionary.csv
└── README.md
```

To check, run `ls data/raw` in the terminal. You should see `train.csv` and `test.csv`.

**Important:** Never commit `train.csv` or `test.csv`. The `.gitignore` file already excludes them, so `git status` should not list them. If it does, stop and ask the team before committing.


