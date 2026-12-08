# Household Electricity Demand Forecasting

## Project Overview

This project investigates household electricity consumption using time-series forecasting and machine learning techniques. The main aim is to predict electricity demand for the next 24 hours and compare traditional statistical models, feature-based machine learning models and a time-series foundation model.

The project also examines daily and weekly consumption patterns, stationarity, the usefulness of additional electrical measurements and the suitability of different models for practical forecasting.

## Dataset

The dataset used in this project is the **Individual Household Electric Power Consumption** dataset from the UCI Machine Learning Repository.

- [Dataset information](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
- [Download dataset](https://archive.ics.uci.edu/static/public/235/individual+household+electric+power+consumption.zip)
- Original frequency: one minute
- Modelling frequency: hourly averages
- Target variable: `Global_active_power` (kW)
- Forecast horizon: 24 hours
- Test period: final 14 days

### Dataset Features

| Variable | Description |
| --- | --- |
| Date and Time | Date and time of measurement |
| Global_active_power | Household active power (kW), the forecasting target |
| Global_reactive_power | Household reactive power (kW) |
| Voltage | Household voltage (V) |
| Global_intensity | Household current intensity (A) |
| Sub_metering_1 | Energy sub-metering for the kitchen (Wh) |
| Sub_metering_2 | Energy sub-metering for the laundry area (Wh) |
| Sub_metering_3 | Energy sub-metering for the water heater and air conditioner (Wh) |

## Project Methodology

| Part | Task | Description |
| --- | --- | --- |
| 1 | Data Preparation and EDA | Handle missing values, resample to hourly data, examine trends, seasonality, ACF, PACF and stationarity tests. |
| 2 | Forecasting Problem | Define the target, 24-hour horizon, chronological train/test split and evaluation metrics. |
| 3 | Benchmark Models | Compare Mean, Naive, Daily Seasonal Naive, Weekly Seasonal Naive and Drift forecasts. |
| 4 | SARIMA | Search model orders using AIC, examine residuals, generate forecasts and prediction intervals. |
| 5 | Additional Features | Investigate electrical measurements and create lag, rolling-window and calendar features; evaluate SARIMAX where appropriate. |
| 6 | Machine Learning | Compare feature-based regression models and assess the contribution of additional features. |
| 7 | Foundation Model | Evaluate a pretrained time-series model, such as Chronos-Bolt, for 24-hour forecasting. |
| 8 | Model Evaluation | Compare models using common metrics, forecast plots, error diagnostics and benchmark improvements. |
| 9 | Critical Analysis | Discuss accuracy, seasonality, feature usefulness, forecast validity, complexity and deployment. |
| 10 | Final Report | Present the methodology, results, figures, limitations and future improvements in a 6–8 page report. |

## Forecasting Models

- **Benchmark models:** Mean, Naive, Daily Seasonal Naive (24 hours), Weekly Seasonal Naive (168 hours) and Drift.
- **Statistical models:** SARIMA and SARIMAX.
- **Feature-based models:** XGBoost, LightGBM or Random Forest, depending on the implemented experiments.
- **Foundation model:** Chronos-Bolt or another suitable pretrained time-series forecasting model.

The SARIMA order search covers all 147 non-seasonal combinations of `p = 0–6`, `d = 0–2` and `q = 0–6`, using AIC to compare successfully fitted candidates under the chosen seasonal specification. Daily seasonality is represented by a seasonal period of 24 hours.

## Feature Engineering

- Historical target lags, such as 1, 24 and 168 hours.
- Rolling averages and standard deviations calculated from historical observations.
- Calendar features, including hour of day, day of week and weekend indicators.
- Additional electrical measurements: `Global_reactive_power`, `Voltage` and `Global_intensity`.

Only information available at the forecast origin should be used for genuine forecasting. Experiments using actual future electrical measurements are treated as conditional forecasts and identified separately to avoid misleading comparisons.

## Model Evaluation

Models are intended to be evaluated on the same final 14-day test period using 24-hour forecast windows and a consistent evaluation protocol.

| Metric | Description |
| --- | --- |
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| sMAPE | Symmetric Mean Absolute Percentage Error |
| MASE | Mean Absolute Scaled Error |

Lower values indicate better forecast accuracy. Forecast plots, residual distributions, residual autocorrelation and percentage improvement over the strongest benchmark are used to support the comparison. Prediction intervals are assessed where supported.

## Technologies Used

Python, Jupyter Notebook, NumPy, Pandas, Matplotlib, Seaborn, Statsmodels, Scikit-learn, and the relevant machine learning and foundation model libraries.

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset using the link above and extract it if the notebook does not download it automatically.
3. Install the Python dependencies required by the notebook.
4. Open the time-series forecasting notebook in Jupyter Notebook or JupyterLab.
5. Run all cells in order to reproduce the analysis, forecasts and evaluation results.

## Conclusion and Future Work

The project aims to identify a suitable forecasting model by balancing prediction accuracy, interpretability, uncertainty, computational cost and ease of deployment. The final model recommendation should be based on the observed test results rather than model complexity alone.

Potential improvements include incorporating weather and holiday data, testing longer evaluation periods, improving hyperparameter selection and evaluating prediction interval coverage.

## Reference

UCI Machine Learning Repository. [Individual Household Electric Power Consumption](https://doi.org/10.24432/C58K54).

## Acknowledgements

This project was developed for academic purposes as part of a time-series forecasting assignment.
