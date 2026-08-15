# Car Price Prediction — ML Project

Predicts used car prices using supervised machine learning (Linear Regression, Decision Tree, Random Forest) on a Kaggle used-car dataset.

## Pipeline

Load CSV → Understand Dataset → Clean Data → EDA + Graphs → Features (X) + Price (y) → Train/Test Split → Categorical Encoding → Train Models (Linear Regression, Decision Tree, Random Forest) → Compare Models → MAE / RMSE / R² → Actual vs Predicted → Predict New Car Price → Conclusion

## Files

- `car_price_prediction.ipynb` — full notebook, **already executed** with all charts, model comparison table, and the final new-car price prediction visible inline (renders directly on GitHub)
- `Used_Car_Dataset.csv` — the dataset used

## Data Cleaning Notes

Real issues found and fixed in this dataset during EDA (this dataset had unusually heavy source-file corruption — all confirmed against the actual CSV, not assumed):
- Duplicate rows removed
- `price(in lakhs)` renamed to `price`
- `seats` column had an extreme outlier (`67000`), capped and imputed with median
- `registration_year` had values corrupted by Excel's auto-date conversion (e.g. `'Dec-20'` instead of `2020`) — parsed back into proper years
- `manufacturing_year` had stray non-year text values (e.g. `'Power Steering'`) — coerced to numeric and backfilled from `registration_year`
- `price` had 3 impossible outlier rows (e.g. ₹70,000+ lakhs for an ordinary hatchback) — dropped
- `mileage(kmpl)` and `torque(Nm)` had unrealistic values (mileage >50 kmpl, torque >17,000 Nm) — capped using IQR
- `max_power(bhp)` was found to be an exact duplicate of `engine(cc)` for 99.8% of rows — a data-collection bug in the source file — dropped from the feature set entirely since it carried no real signal
- ~50 rows (~3%) had their categorical columns shifted (e.g. an engine-cc value landing inside `ownsership`, a year landing inside `transmission`) — a row-level column-misalignment bug in the source file, so those rows were dropped rather than guess-repaired

**Result after cleaning:** 1500 usable rows (from 1553), Random Forest achieved **R² ≈ 0.79** on held-out test data.

## Models Used

| Model | Type |
|---|---|
| Linear Regression | Baseline linear model |
| Decision Tree Regressor | Non-linear, single tree |
| Random Forest Regressor | Ensemble of trees |

## Evaluation Metrics

- **R² Score** — proportion of variance explained
- **MAE** — Mean Absolute Error
- **RMSE** — Root Mean Squared Error

## How to Run

1. Clone this repo
2. Add your dataset CSV to the project folder
3. Update the filename in the notebook's first cell (`pd.read_csv("your_dataset.csv")`)
4. Run all cells top to bottom in Jupyter Notebook, JupyterLab, or Google Colab

## Author

Varshini P
