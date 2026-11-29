# Global Terrorism Data Analysis (1970–2017)

Exploratory data analysis of the **Global Terrorism Database (GTD)**: 181,691 incidents and 135 attributes from 1970 to 2017. The notebook cleans the raw data and uses pandas, Matplotlib and Seaborn to look at where attacks happen, how deadly they are and what drives their success.

## Questions explored

- Which countries have the most attacks, and which have the most fatalities?
- What are the total, mean, median and maximum fatalities per incident?
- What share of attacks succeed?
- Is there a seasonal (monthly) pattern?
- Are suicide attacks deadlier and more successful than other attacks?
- Which of the most common attack types is deadliest?

## Key findings

- **Iraq** has the most recorded incidents (24.6k), followed by **Pakistan** (14.4k), **Afghanistan** (12.7k) and **India** (12.0k).
- About **89%** of recorded attacks were classified as successful.
- The **median** incident has 1 fatality while the maximum is 1,570, so a small number of mass-casualty events dominate the totals.
- Among the three most common attack types, **armed assaults** and **assassinations** have a higher median death toll than bombings/explosions.

## Data cleaning

- Profiled missing values per column and dropped columns with too much missing data (135 → 47 columns)
- Imputed the remaining gaps in categorical and numeric columns
- Removed identifier columns and incidents with an unknown month for the seasonal analysis

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter

## Run it

1. Download the GTD CSV from [Kaggle](https://www.kaggle.com/datasets/START-UMD/gtd) (or from [START, University of Maryland](https://www.start.umd.edu/gtd/)) and save it next to the notebook as `Global-Terrorism-db.csv`.
2. Install the dependencies and open the notebook:

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Global_Terrorism_Project.ipynb
```

The dataset isn't included in this repository because of its size and license.
