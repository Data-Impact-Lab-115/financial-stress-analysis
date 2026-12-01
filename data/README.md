## How to get the data

The dataset was provided for the Capstone Project (The Incubator Hub, DSA 2.0). The raw data files are **not stored in this repository**, so each teammate needs to download them separately.

1. Download the project folder from: **[paste the download link or name the person who shares it]**
2. Unzip it if it arrives as a `.zip` file.
3. Copy the files into the repository as shown below.
4. Rename them if needed so the names match exactly.

| File to download | Save it as | Folder |
|---|---|---|
| Train (1) | `train.csv` | `data/raw/` |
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