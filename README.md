![Deaths and disappearances recorded by region, 2014-2021](<WhatsApp Image 2026-12-08 at 12.24.52 AM.jpeg>)

# Missing Migrants Analysis

What patterns exist in migrant deaths and disappearances?

## The question

The IOM Missing Migrants Project records incidents in which migrants died or went missing on irregular migration routes. The question here: how complete is that data, and where do the deaths actually concentrate between 2014 and 2021?

## The data

The IOM Missing Migrants Project dataset, public on Kaggle: `snocco/missing-migrants-project`. The file used is `MM_14_21.csv`: 9,906 recorded incidents, 22 columns, covering 2014–2021. The CSV is **not included** in this repository, the notebook downloads it itself.

## The method

Cleaning and exploratory analysis in Python:

- Dropped two bookkeeping columns (`Unnamed: 0`, `Incident ID`) and 43 exact duplicate rows.
- Dropped five columns that were too incomplete to use: Minimum Estimated Number of Missing (89.6% missing), Number of Children (87.5%), Number of Survivors (85.0%), Number of Females (80.9%), Number of Males (41.1%).
- Filled `Migration route` with "Unknown" (22.6% missing) and `URL` with "Not Provided" (20.8% missing).
- Imputed the 5.4% missing `Number Dead` with the median of its group (cause of death × route × year). That left 6 rows, and the remaining incomplete rows were dropped.
- Kept the extreme values on purpose: an incident with 1,022 dead and missing is a real event, not a data error.
- Derived date fields (day of week, period of day), split coordinates into latitude and longitude, and grouped causes of death into broad categories.

Result: 9,805 incidents × 13 columns. The main finding below is computed from that cleaned frame.

## Main finding

Deaths concentrate in a few incidents and in one sea route:

- The distribution is heavily skewed. The median incident records 1 death while the mean is 2.7, and 67% of all incidents record exactly one death. The largest single incident is 1,022 dead and missing.
- The Mediterranean is 17.6% of the 9,805 incidents but 50.7% of the 45,914 dead and missing. The Central Mediterranean alone is 9.2% of incidents and 40.9% of the dead and missing.
- Drowning is the leading recorded cause: 26.4% of incidents but 61% of all dead and missing.
- Incident counts and the death toll move differently. Recorded incidents peak at 1,815 in 2019, while the dead and missing total peaks at 8,081 in 2016 and is still 5,052 in 2021.

## Tools used

`Python`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `kagglehub`

## How to run / reproduce

The notebook downloads the dataset itself, so there is nothing to place by hand:

```bash
pip install pandas numpy matplotlib seaborn kagglehub jupyter
jupyter notebook analysis.ipynb
```

Cell 7 calls `kagglehub.dataset_download("snocco/missing-migrants-project")` and cell 8 reads `MM_14_21.csv` from the folder it returns. The dataset is public, so no Kaggle account or API token is needed. The final four cells print the numbers quoted above.

## Contents

- `analysis.ipynb` — the analysis notebook, saved with its outputs. The last cells print the region, route, cause and yearly tables the main finding is read from.
- `README.md` — this file.
- `WhatsApp Image 2026-12-08 at 12.24.52 AM.jpeg` — the banner image above.

## Notes

- 22.7% of the cleaned incidents have no recorded route, so the route shares are a lower bound for the routes that are named.
- `Number Dead` was imputed for 5.4% of the rows (group median). `Total Number of Dead and Missing` was never imputed.
- These are recorded incidents, not a full count of deaths. Reporting coverage varies by region and route.
- The `Information Source` and `Source Quality` columns were dropped before the analysis.
- No raw datasets, exam papers, lecture material, or third-party work are included in this repository.

---

Hamsa Hani Elassal · [github.com/Hamsa-Elasaal](https://github.com/Hamsa-Elasaal)
