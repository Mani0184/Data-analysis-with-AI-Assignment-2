# Data-analysis-with-AI-Assignment-2
The assignment is split into these parts; 

 

Download and prepare the UCI Individual Household Electric Power Consumption dataset, including parsing the timestamp, checking missing values, resampling if required, and producing initial time-series plots.
Define the forecasting problem clearly, including the target variable, forecast horizon, train/test split, and evaluation metrics.
Model and forecast household electricity demand with several benchmark models, including mean, naive, daily seasonal naive, weekly seasonal naive, and drift forecasts.
Model and forecast household electricity demand with a SARIMAX model, using appropriate daily seasonality and selected exogenous variables where justified.
Add other measured variables and time-based features in the modelling to check if these additional features improve the modelling.
Model and forecast household electricity demand with a feature-based machine-learning model, such as XGBoost, LightGBM, Random Forest, or histogram gradient boosting.
Model and forecast household electricity demand with a time-series foundation model, such as Chronos, TimesFM, or TimeGPT, and compare its performance against the simpler models.
Evaluate all models using common accuracy metrics, forecast plots, error diagnostics, and comparison against the strongest benchmark model.
Answer several questions about model performance, model complexity, data leakage, covariate availability, and whether the more complex models are justified.
Write a 6–8 page report describing the dataset, preprocessing, modelling methods, evaluation design, results, limitations, and final model recommendation.
Maintain and document the full analysis as a reproducible GitHub repository or Google Colab, including reusable source code, notebooks, outputs, and a runnable pipeline script.
 

Assignment Tasks: 

Part 1:

Retrieve the data:
We will be using the publicly available data from here: https://archive.ics.uci.edu/static/public/235/individual+household+electric+power+consumption.zip
The data are sampled every minute.
You may need to bin the data up using e.g. Pandas, to hourly averages to make modelling more manageable.
Make initial plots of the data and perform any exploratory data analysis (EDA).
Identify what components there are in the time series. Is there and seasonal component?
Perform all the time series analysis tasks to test for non-stationarity

Part 2:

Define the forecasting problem clearly, including the target variable, forecast horizon, train/test split, and evaluation metrics

Part 3:

Model with a range of benchmark models that have been discussed in lecture 1 of time series content.
For example: Mean, Naive, Seasonal naive and Drift forecasts.
Use a 24 hour forecast horizon.

Part 4:

Define an autoregressive model: use SARIMA if you believe there to be a seasonal component (hint, use the statsmodel package).
Assess the data for stationarity. Make stationary if needed.
Find the best model parameters: p,d,q(P,D<Q) using the AIC likelihood method discussed in class. You must loop over all possible parameter combinations for p=[0,6], d=[0,2] and q=[0,6]
Assess the model fit by inspecting the data-model residuals - i.e making another ACF plot on the model residuals and also inspecting the distribution of the residuals.
Forecast the next 24 hours of the available data.
Test model performance predictions using e.g. rmse.
Add confidence intervals on forecasts 

Part 5:

Add other measured variables and time-based features, including Global_reactive_power, Voltage, Global_intensity, in the modelling to check if these additional features improve the modelling.
These features are included in the data set, but you will also need to define some additional ones from this data.

Part 6:

Model the data and additional features data with a feature-based regression model.
For example, such as XGBoost, LightGBM, Random Forest
Use last 14 days as text period.
Forecast the next 24 hours.

Part 7:

Model and forecast household electricity demand with a time-series foundation model, such as Chronos, TimesFM, or TimeGPT, and compare its performance against the simpler models. Note that some foundation models may require API calls. The models discussed in class are easiest to use here.
Forecast the next 24 hours of the available data.
Compute appropriate evaluation metrics
 
Part 8:

Evaluate all models using common accuracy metrics, forecast plots, error diagnostics, and comparison against the strongest benchmark model.

Part 9:

Answer these 6 questions about the analysis. The answers must be included in the report.
Which benchmark model is strongest — naive, daily seasonal naive, weekly seasonal naive, or drift — and what does this tell you about the structure of appliance energy use?
Does the SARIMAX model improve on the strongest seasonal benchmark? Discuss whether daily seasonality, autocorrelation, and exogenous variables are adequately captured.
Does the XGBoost or feature-based model improve when lag, rolling-window, time-of-day, and other measured variables are added? Which feature groups appear most useful?
Does the foundation model outperform the simpler benchmark, SARIMAX, and feature-based models? Is the improvement, if any, large enough to justify the extra complexity?
Which variables would genuinely be known at the forecast origin? If you use future Global_reactive_power, Voltage, Global_intensity values from the test set, is this a true forecast or a conditional forecast?
Based on accuracy, interpretability, uncertainty, computational cost, and ease of deployment, which model would you recommend for practical household electricity demand forecasting, and why?

Part 10: 

Write an 6 to 8 page report describing the modelling, forecasts and inferences. This includes figures and references. References should be no more than 0.5 pages
Include plots of all the model forecasts
Include a table of the evaluation metrics used to compare the different models
An essential element to scoring high marks in this assignment is a critical analysis of your work and results. You should not merely state your numerical results.
Instead, make sure to discuss why the results are as they are based on your code and model. Think about the motivation behind your choices and how they may have affected the results.
Comment on how the forecasts compare to the real data collected after the modelling/forecasted part.
To convey this, construct a narrative of your analysis including images, plots and summary statistics.
Discuss future improvements that could be made to this analysis. Cite papers where appropriate.

