# Household Power Consumption Forecasting

This repository contains a reproducible time-series forecasting pipeline for modelling and forecasting household electricity consumption.

The project uses the **UCI Individual Household Electric Power Consumption** dataset. The dataset contains one-minute measurements of electric power consumption from a single household over almost four years.

The aim of this assignment is to compare simple benchmark models, a SARIMAX model, a feature-based machine-learning model, and a time-series foundation model.

## Project aim

The aim of this assignment is to forecast short-term household electricity demand and evaluate whether more complex models improve on simple benchmark methods.

The main questions are:

1. How well do simple benchmark models forecast household electricity demand?
2. Does a SARIMAX model improve on the benchmark forecasts?
3. Do additional measured variables and time-based features improve forecast accuracy?
4. Does a feature-based machine-learning model improve performance?
5. Does a time-series foundation model such as Chronos, TimesFM, or TimeGPT provide additional benefit?
6. Which model would be most suitable for practical household energy forecasting?

## Dataset

The dataset is the **Individual Household Electric Power Consumption** dataset from the UCI Machine Learning Repository.

The data contain one-minute measurements of household electricity consumption. All calendar timestamps are present, but some measurement values are missing.

The original variables include:

```text
Date
Time
Global_active_power
Global_reactive_power
Voltage
Global_intensity
Sub_metering_1
Sub_metering_2
Sub_metering_3
```

The main target variable for this assignment is:

```text
Global_active_power
```

This is the household global active power, measured in kilowatts.

## Forecasting task

The main forecasting task is:

```text
Forecast household global active power over the next 24 hours.
```

The original data are sampled every minute, but students may resample the data to hourly averages to make modelling more manageable.

For hourly data, the 24-hour forecast horizon is:

```python
horizon = 24
```

The recommended test period is the final 28 days of the dataset:

```python
test_steps = 28 * 24
```

Students may optionally evaluate shorter or longer horizons, such as 6 hours, 24 hours, or 7 days.

## Models

The project should compare the following model classes.

### 1. Benchmark models

Include several simple benchmark forecasts:

```text
Mean forecast
Naive forecast
Daily seasonal naive forecast
Weekly seasonal naive forecast
Drift forecast
```

For hourly data:

```text
Daily seasonal naive: same hour yesterday, lag 24
Weekly seasonal naive: same hour last week, lag 168
```

The seasonal naive forecasts are important because household electricity demand often follows daily and weekly routines.

### 2. SARIMAX model

Fit a SARIMAX model to the global active power series.

For hourly data, a simple starting point is:

```python
order = (1, 0, 1)
seasonal_order = (1, 1, 1, 24)
```

This captures short-term autocorrelation and daily seasonality.

Students may fit:

```text
Target-only SARIMA/SARIMAX
SARIMAX with exogenous variables
```

Possible exogenous variables include:

```text
Global_reactive_power
Voltage
Global_intensity
```

Students should think carefully before using the sub-metering variables as covariates, because these are components of household electricity use and may be too directly related to the target.

### 3. Feature-based model

Fit a feature-based machine-learning model such as:

```text
XGBoost
LightGBM
Random Forest
HistGradientBoostingRegressor
```

The feature table should include:

```text
Lagged global active power
Rolling means
Rolling standard deviations
Hour-of-day features
Day-of-week features
Weekend indicator
Month features
Additional measured electrical variables
```

Students should ensure that lagged and rolling features use only past observations.

### 4. Foundation model

Fit a time-series foundation model such as:

```text
Chronos
TimesFM
TimeGPT
```

The foundation model may be used as:

```text
Target-only forecasting model
Covariate-informed forecasting model, if supported
Zero-shot model
Fine-tuned or adapted model, if appropriate
```

Students should clearly explain how the foundation model is being used and whether it has access to covariates.

## Feature sources

The project uses three main types of features.

### Original measured variables

These come directly from the dataset:

```text
Global_active_power
Global_reactive_power
Voltage
Global_intensity
Sub_metering_1
Sub_metering_2
Sub_metering_3
```

### Time-based features

These are created from the timestamp:

```text
hour
dayofweek
month
is_weekend
hour_sin
hour_cos
dow_sin
dow_cos
month_sin
month_cos
```

Example:

```python
data["hour"] = data.index.hour
data["dayofweek"] = data.index.dayofweek
data["month"] = data.index.month
data["is_weekend"] = (data["dayofweek"] >= 5).astype(int)

data["hour_sin"] = np.sin(2 * np.pi * data["hour"] / 24)
data["hour_cos"] = np.cos(2 * np.pi * data["hour"] / 24)

data["dow_sin"] = np.sin(2 * np.pi * data["dayofweek"] / 7)
data["dow_cos"] = np.cos(2 * np.pi * data["dayofweek"] / 7)
```

### Lag and rolling features

These are created from the target variable, `Global_active_power`.

For hourly data:

```python
data["lag_1"] = data["Global_active_power"].shift(1)
data["lag_24"] = data["Global_active_power"].shift(24)
data["lag_168"] = data["Global_active_power"].shift(168)

data["roll_mean_24"] = data["Global_active_power"].shift(1).rolling(24).mean()
data["roll_std_24"] = data["Global_active_power"].shift(1).rolling(24).std()
```

The `.shift(1)` is important because it prevents the model from using the current or future value of the target variable.

## Repository structure

A suggested structure is:

```text
household-power-forecasting/
│
├── README.md
├── requirements.txt
├── environment.yml
├── .gitignore
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_download_and_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_benchmark_models.ipynb
│   ├── 04_sarimax_models.ipynb
│   ├── 05_feature_based_models.ipynb
│   ├── 06_foundation_model.ipynb
│   └── 07_model_comparison.ipynb
│
├── src/
│   └── household_power/
│       ├── __init__.py
│       ├── config.py
│       ├── pipeline.py
│       ├── data.py
│       ├── features.py
│       ├── evaluation.py
│       ├── plotting.py
│       └── models/
│           ├── __init__.py
│           ├── benchmarks.py
│           ├── sarimax.py
│           ├── feature_models.py
│           └── foundation.py
│
├── scripts/
│   ├── download_data.py
│   ├── make_features.py
│   ├── run_pipeline.py
│   └── evaluate_models.py
│
├── outputs/
│   ├── figures/
│   ├── forecasts/
│   ├── metrics/
│   └── model_objects/
│
└── tests/
    ├── test_features.py
    ├── test_evaluation.py
    └── test_benchmarks.py
```

Do not commit large raw data files to GitHub. The pipeline should be able to download or recreate the processed dataset.

## Installation

Create a Python environment.

Using `venv`:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

A minimal `requirements.txt` should include:

```text
numpy
pandas
matplotlib
scikit-learn
statsmodels
```

If using XGBoost:

```text
xgboost
```

If using TimeGPT:

```text
nixtla
```

If using Chronos or TimesFM, additional packages such as `torch`, `transformers`, or model-specific dependencies may be required.

## Running the pipeline

The full analysis should be reproducible from the command line.

The main pipeline entry point should be:

```bash
python scripts/run_pipeline.py
```

The pipeline should:

1. Download or load the dataset.
2. Parse the timestamp from the `Date` and `Time` columns.
3. Handle missing values.
4. Resample the one-minute data to hourly averages.
5. Create time, lag, rolling, and measured-variable features.
6. Split the data into training and test sets.
7. Fit benchmark models.
8. Fit the SARIMAX model.
9. Fit the feature-based model.
10. Fit or call the foundation model.
11. Evaluate all forecasts.
12. Save forecasts, metrics, and plots.

## Outputs

The pipeline should save forecasts to:

```text
outputs/forecasts/all_forecasts.csv
```

This file should contain the actual values and model forecasts:

```text
actual
mean
naive
seasonal_naive_daily
seasonal_naive_weekly
drift
sarimax
feature_model
foundation_model
```

The pipeline should save model comparison metrics to:

```text
outputs/metrics/model_comparison.csv
```

This file should contain:

```text
model
MAE
RMSE
MASE
Bias
```

The pipeline should save figures to:

```text
outputs/figures/
```

Suggested figures include:

```text
forecast_comparison.png
error_diagnostics.png
residual_acf.png
feature_importance.png
```

## Evaluation metrics

All models should be evaluated on the same test period.

Required metrics:

```text
MAE
RMSE
MASE
Bias
```

Students should compare all models against the strongest benchmark, not just against each other.

## Data leakage

Students must avoid data leakage.

Examples of leakage include:

```text
Using future values of Global_active_power in lag or rolling features
Creating rolling features without shifting the target first
Scaling the full dataset before the train-test split
Using future covariates without discussing forecast realism
Choosing the final model based only on test-set performance
```

Important point:

```text
Future time-of-day and day-of-week variables are known in advance. Future measured electrical variables may not be known in a real operational forecast. If realised future values are used from the test set, the result should be described as a conditional forecast.
```

## Questions to answer

The analysis should answer the following questions:

1. Which benchmark model is strongest, and what does this reveal about household electricity demand?
2. Does SARIMAX improve on the strongest benchmark?
3. Does the feature-based model improve when lag, rolling, time, and measured electrical variables are added?
4. Does the foundation model outperform the simpler models?
5. Which covariates would genuinely be known at the forecast origin?
6. Which model would you recommend for practical household power forecasting, and why?

## Tests

The repository should include simple tests for important functions.

Examples:

```text
test that forecast lengths match the test period
test that MASE is zero for a perfect forecast
test that lag features do not use future target values
test that the processed dataset has no missing target values
```

Run tests using:

```bash
pytest
```

## Good practice

Students should follow these principles:

```text
Use clear function names.
Keep reusable code in src/.
Keep notebooks for exploration and explanation.
Keep scripts small and focused.
Do not commit large raw data files.
Make the pipeline reproducible from a fresh clone.
Set random seeds where relevant.
Compare every advanced model against simple benchmarks.
Explain whether covariates are known at the forecast origin.
Document any modelling assumptions.
```

## Expected submission

The submitted repository should include:

```text
README.md
requirements.txt or environment.yml
source code in src/
pipeline script in scripts/
notebooks showing exploration and results
generated metrics and figures
```

The repository should run from a fresh clone using the instructions in this README.
