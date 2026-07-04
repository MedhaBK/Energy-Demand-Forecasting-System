# EnerCast — Energy Demand Forecasting System

Energy grid operators need accurate consumption forecasts to balance supply and prevent outages.
This project forecasts hourly energy demand for the AEP region using 17 years of consumption data
(121,273 hourly records, 2004–2018).

---

## What Was Done

- **EDA** — mapped demand patterns by hour, day, and month; retained extreme consumption values
  (23,000–26,000 MW) as domain-valid weather peaks rather than noise.
- **Feature engineering** — lag features (`lag1`, `lag24`, `lag168`) and rolling statistics
  (24h and 168h mean/std) to encode recent consumption history.
- **Four models compared** — Linear Regression (baseline), Random Forest, XGBoost, and SARIMA;
  SARIMA captures seasonal structure statistically while XGBoost leverages engineered lag features —
  both approaches benchmarked against each other.
- **Models exported** to `.joblib` for deployment-ready inference.

---

## Stack
`Python` · `Pandas` · `Scikit-learn` · `XGBoost` · `Matplotlib` · `SARIMA`  
Dataset: [AEP Hourly — Kaggle](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption)

---
