# WTI Crude Oil Price Forecasting

## Project Overview

This project uses **R** and time series forecasting techniques to
analyse historical West Texas Intermediate (WTI) crude oil futures
prices and forecast future prices. It examines the time-series behaviour
of crude oil prices, checks stationarity, compares forecasting models,
and evaluates forecast accuracy using a holdout test dataset.

## Objectives

-   Explore historical WTI crude oil price movements.
-   Examine the time-series properties of the price data.
-   Assess stationarity using the Augmented Dickey-Fuller (ADF) test.
-   Identify and compare suitable ARIMA models.
-   Compare ARIMA forecasts with benchmark univariate forecasting
    methods.
-   Evaluate model performance using forecast accuracy measures.

## Dataset

The project uses historical WTI Crude Oil Futures data. The supplied
dataset contains the following fields:

  Variable     Description
  ------------ -----------------------------
  `Date`       Observation date
  `Price`      WTI crude oil futures price
  `Open`       Opening price
  `High`       Highest price
  `Low`        Lowest price
  `Vol.`       Trading volume
  `Change %`   Percentage price change

The R code uses the `Price` variable for the time-series analysis. The
dataset in the supplied project covers observations from January 2020 to
December 2025.

## Methodology

### 1. Data preparation and exploration

The dataset is imported into R, the date variable is converted to Date
format, and observations are arranged from oldest to newest. The price
series is plotted to explore its historical movement.

### 2. Training and testing data

The observations are divided chronologically into: - **70% training
data** for model fitting. - **30% testing data** for out-of-sample
forecast evaluation.

### 3. Stationarity assessment

The project examines the series using: - Autocorrelation Function
(ACF) - Partial Autocorrelation Function (PACF) - Augmented
Dickey-Fuller (ADF) test

The code also examines the first-differenced series.

### 4. ARIMA model development

Five candidate ARIMA specifications are fitted and compared:

-   ARIMA(1,1,1)
-   ARIMA(0,1,1)
-   ARIMA(1,1,0)
-   ARIMA(2,1,2)
-   ARIMA(0,1,0) --- Random Walk

Model comparison considers AIC, BIC, Mean Absolute Percentage Error
(MAPE), Mean Squared Error (MSE), and the Ljung-Box test for residual
autocorrelation. The code selects the ARIMA model primarily using the
lowest test-set MAPE.

### 5. Benchmark forecasting methods

The project also includes univariate forecasting methods for
comparison: - Naive method - Simple Exponential Smoothing (SES) - Holt's
method

Forecast accuracy measures include RMSE, MAE, MAPE, MPE, and MASE. The
code compares the benchmark methods and the selected ARIMA model.

### 6. Forecast evaluation

Forecasts are compared with actual test-period observations. The
forecast results file contains actual values, point forecasts, and 80%
and 95% prediction interval bounds.

## Tools and R Packages

-   **R / RStudio** -- Statistical analysis and forecasting
-   `forecast` -- ARIMA and benchmark forecasting methods
-   `tseries` -- Augmented Dickey-Fuller stationarity test
-   `ggplot2` -- Data visualisation
-   `zoo` -- Time-series data support
-   `readr` -- Data import

The code also uses R's built-in time-series and plotting functions.

## Repository Structure

``` text
.
├── README.md
├── project.Rproj
├── Crude Oil WTI Futures Historical Data (1).csv
└── wti_forecast_results.csv
```

-   `project.Rproj` -- RStudio project file.
-   `Crude Oil WTI Futures Historical Data (1).csv` -- Historical WTI
    futures data used by the analysis.
-   `wti_forecast_results.csv` -- Forecast output containing actual
    values, forecasts, and prediction intervals.
-   The R analysis script should also be added to the repository as an
    `.R` file so the analysis can be reproduced.

## How to Run

1.  Download or clone this repository.

2.  Open `project.Rproj` in RStudio.

3.  Ensure the historical CSV file is in the project working directory.

4.  Install the required packages if they are not already installed:

    ``` r
    install.packages(c("readr", "forecast", "tseries", "ggplot2", "zoo"))
    ```

5.  Open and run the R analysis script from top to bottom.

## Notes

-   Forecasts are estimates based on historical price patterns and are
    not guarantees of future crude oil prices.
-   The analysis is intended for educational and statistical modelling
    purposes, not as investment advice.
-   Before publishing, check that the R script is included and that its
    data file path matches the repository structure.
-   The supplied project archive includes RStudio session-state files.
    These are not required to reproduce the analysis and generally
    should not be uploaded to GitHub.
