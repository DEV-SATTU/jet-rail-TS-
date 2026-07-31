# JetRail Ridership Forecasting

## Problem Statement

Unicorn Investors are evaluating an investment in JetRail, a new high-speed transportation service. The investment case hinges on a single question: **can JetRail reach more than 1 million monthly users within the next 18 months?**

This project uses hourly ridership data collected since JetRail's inception to forecast traffic for the next 7 months and assess that milestone.

## Data

- **Train.csv** — hourly ridership counts (`Datetime`, `Count`) from JetRail's launch through the end of the historical record.
- **Test.csv** — the future 7-month window to be forecasted (dates only, no ridership counts).

Datetime strings are parsed with format `%d-%m-%Y %H:%M`.

## Exploratory Data Analysis

The EDA tests the hypotheses laid out in the problem statement:

- **Overall trend**: hourly and daily-aggregated plots of ridership over the full history, to check for sustained growth.
- **Weekday vs. weekend**: average traffic compared across an `IsWeekend` flag, to test whether ridership is commuter-driven.
- **Hourly pattern**: average traffic by hour of day, to check for peak-hour usage.

Supporting time features engineered for this analysis: `Year`, `Month`, `Day`, `Hour`, `Weekday`, `IsWeekend`.

## Preprocessing

Hourly data is resampled to **daily totals** (`resample('D').sum()`), since the forecasting task and investment question are framed in monthly/daily terms rather than hourly.

Because this is time series data, the train/validation split is **chronological, not random**: the last 60 days of the historical daily series are held out as a validation set, with everything before that used for training.

## Modeling

Two forecasting approaches are fit on the daily series and compared on validation RMSE:

1. **Linear Regression baseline** — a simple linear trend fit against a day-index, capturing overall growth but ignoring seasonality.
2. **Holt-Winters Exponential Smoothing** — fit across all four combinations of `trend` (`add`/`mul`) and `seasonal` (`add`/`mul`) with a 7-day seasonal period, to capture weekly seasonality directly. Configurations that fail to converge are recorded as failed rather than silently dropped.

## Model Comparison

All fitted models (Linear Regression + the four Holt-Winters configurations) are ranked by validation RMSE. The best-performing configuration is selected automatically for the final forecast. A caveat is noted in the workflow: if the winning Holt-Winters configuration threw a convergence warning during fitting, its RMSE should be treated with some caution, as it may be fitting noise rather than a genuinely better pattern.

## Final Forecast

The best model (by validation RMSE) is refit on the **entire** historical daily series and used to forecast forward through the `Test.csv` window (7 months). The forecast is then:

- Plotted against historical daily ridership.
- Aggregated into monthly totals.
- Checked against the 1-million-user monthly threshold.

## Results

- Weekday traffic was higher than weekend traffic, and a clear peak-hours pattern was present in the hourly breakdown — both consistent with commuter-driven (office/college) ridership.
- A clear upward trend was confirmed across the historical daily series.
- Holt-Winters Exponential Smoothing outperformed the Linear Regression baseline, with the best configuration reaching a validation RMSE of roughly **1,600–2,600**, versus **~4,060** for the linear baseline — because it captures weekly seasonality directly instead of assuming a purely straight-line trend.
- The 7-month forecast projects monthly ridership in the **400,000–500,000** range. **None of the forecasted months are expected to cross 1 million monthly users.**

## Conclusion

Based on the historical growth and weekly seasonality pattern alone, the forecast does not support the investment case within the 18-month window. This projection assumes historical patterns continue unchanged — it does not account for external factors (marketing campaigns, service expansions, economic shifts) that could accelerate or slow adoption and change the outcome.

## Tech Stack

- `pandas`, `numpy` — data handling and resampling
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` (`LinearRegression`, `mean_squared_error`) — baseline model and evaluation
- `statsmodels` (`ExponentialSmoothing`) — Holt-Winters time series forecasting
