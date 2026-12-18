# Turbofan Engine Predictive Maintenance (NASA C-MAPSS)

## Overview
This project implements an end-to-end predictive maintenance pipeline to estimate the Remaining Useful Life (RUL) of aircraft turbofan engines using the NASA C-MAPSS (FD001) dataset. Combining a mechanical engineering perspective with machine learning and business intelligence, the workflow moves from raw sensor telemetry to an interactive fleet monitoring dashboard.

## Tools & Libraries
* **Python:** Pandas, NumPy, Matplotlib, Scikit-Learn
* **Visualization & BI:** Microsoft Power BI

## Methodology
1. **Target Formulation (RUL):** Calculated the Remaining Useful Life for each engine unit in the training set (`max_cycle - time_cycles`).
2. **Data Cleaning:** Dropped 5 constant features (`setting_3`, `s_1`, `s_10`, `s_18`, `s_19`) with zero variance (`std == 0`) that carried no predictive signal.
3. **Exploratory Data Analysis:** Tracked sensor behavior across engine lifecycles to observe physical degradation patterns prior to failure.
4. **Piecewise Linear RUL (Clipping):** Because turbofan engines operate normally during their early lifecycle before noticeable wear begins, the training target was capped at **125 cycles**. This prevented the model from overfitting to healthy operational noise and focused learning on the actual degradation phase.
5. **Modeling & Evaluation:** Trained a Random Forest Regressor and evaluated predictions against 100 unseen test engines using Root Mean Squared Error (RMSE).
6. **Reporting:** Exported test predictions (`turbofan_predictions.csv`) to build an interactive Power BI dashboard for maintenance decision-making.

## Results
* **Baseline RMSE:** 26.60 cycles
* **Optimized RMSE (with 125-cycle cap):** **18.05 cycles** (~32% error reduction)
* **Key Degradation Indicators:** High-Pressure Compressor static pressure (`s_11`) and cumulative operational cycles (`time_cycles`).

## Visualizations & Dashboard

### Model Performance & Feature Importance
![Model Performance](model_performance.png)

### Fleet Health Monitoring Dashboard
![Power BI Dashboard](powerbi_dashboard.png)

## Files in this Repository
* `*.ipynb` — Jupyter Notebook containing data preprocessing, EDA, modeling, and evaluation.
* `turbofan_predictions.csv` — Final model predictions, actual RUL values, and absolute error per engine.
* `Turbofan_Dashboard.pbix` — Power BI report file.
