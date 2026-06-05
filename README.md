# Rossmann Store Sales — Kaggle Competition

## Background

This repository contains the solution developed for the Rossmann Store Sales competition hosted on Kaggle. The objective of the competition is to forecast daily sales for a chain of over 1,000 Rossmann drug stores located across Germany, up to six weeks in advance. Accurate sales forecasting allows store managers to optimize staffing, inventory, and promotional planning. The competition dataset spans several years of historical sales data and includes store-specific attributes that influence sales behavior.

---

## Objective

Predict the daily sales (`Sales`) for each store in the test set. Model performance is evaluated using the Root Mean Square Percentage Error (RMSPE) on stores that were open and had non-zero sales.

---

## Repository Structure

```
└── notebook_rossmann.ipynb    # Full pipeline: data loading, feature engineering, modeling and submission
```

---

## Data Sources

All data is sourced from the official Kaggle competition dataset:

- `train.csv` — Historical sales data for 1,115 stores from January 2013 to July 2015
- `test.csv` — Store and date combinations for which sales must be predicted
- `store.csv` — Supplementary information about each store (type, assortment, competition distance, promotions)
- `sample_submission.csv` — Required submission format

Additional publicly available datasets were integrated as external features:

- **Climate data** — Daily meteorological records for each of the 16 German federal states, including temperature, precipitation, sunshine duration, and humidity, sourced from the German Weather Service (DWD)
- **Socioeconomic indicators** — Regional data including consumer price index, employment figures, births, deaths, electricity production, and traffic accidents, aggregated at the state level

---

## Modeling Approach

The pipeline begins with loading and merging the base competition datasets by store identifier. Each store was then mapped to its corresponding German federal state using a geographic lookup, which allowed the integration of state-level climate and socioeconomic features.

Climate data was loaded separately for each of the 16 federal states and merged with the training and test sets by state and date. A synthetic state was created for the combined region of Bremen and Lower Saxony (HB,NI) by averaging the climate records of both states. Missing climate values were imputed using the median per state and month, with a global median fallback for any remaining nulls.

Feature engineering included extraction of temporal variables from the date column, encoding of categorical store attributes, and construction of promotion-related indicators. Sales were log-transformed using the natural logarithm to reduce skewness and improve model stability, and predictions were reverted using the inverse transform before submission.

The final model is a stacking ensemble with passthrough, combining multiple base learners to improve generalization. Predictions were clipped to a minimum of zero to prevent negative sales values. The mean predicted sales (5,782) aligns closely with the training set mean (5,774), which validates the consistency of the predictions.

---

## Technical Stack

The project was developed entirely in Python on the Kaggle Notebooks platform using the following libraries: Pandas, NumPy, scikit-learn, Matplotlib, and Seaborn.


The submission file contains 41,088 predictions with no negative values, a minimum of 0.00, and a maximum of 38,764. The distribution of predictions is consistent with the historical training data, indicating that the model generalizes appropriately to unseen stores and dates.
