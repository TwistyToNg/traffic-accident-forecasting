# Traffic Accident Forecasting System

Time-series forecasting project for analyzing historical traffic accident patterns and producing future incident projections.

The goal is to demonstrate a complete applied data science workflow: prepare accident-count data, build a forecasting model, inspect diagnostics, compare in-sample and out-of-sample behavior, and package the result as reproducible artifacts.

## Project Goals

- Identify trend and seasonality in accident frequency.
- Build a forecasting model for future accident counts.
- Generate diagnostic plots for residuals and forecast quality.
- Export interactive HTML reports for review.
- Provide a saved model artifact for reuse or later deployment.

## Repository Contents

- `accident_forecast_model.pkl` - trained forecasting model artifact
- `forecast_result.png` - summary forecast visualization
- `In-Sample Forecast Plot.html` - interactive in-sample fit review
- `Out-of-Sample Forecast Plot.html` - interactive forecast review
- `Diagnostics Plot.html` - model diagnostic report
- `Residuals Plot.html` - residual behavior visualization

## Method

The workflow follows a standard forecasting pipeline:

1. Load and clean historical accident data.
2. Convert the observations into a time-indexed series.
3. Inspect stationarity, trend, and seasonal behavior.
4. Train candidate time-series models.
5. Select a model using validation performance and diagnostics.
6. Export the fitted model and visual review artifacts.

## Tech Stack

- Python
- pandas
- PyCaret time-series tooling
- Plotly interactive reports
- Matplotlib
- Pickle model serialization

## How To Review

Open the generated HTML files in a browser to inspect model behavior:

- `Diagnostics Plot.html`
- `In-Sample Forecast Plot.html`
- `Out-of-Sample Forecast Plot.html`
- `Residuals Plot.html`

The static summary is available in `forecast_result.png`.

## Notes

The repository currently focuses on model artifacts and visual outputs rather than a packaged application. A production version would add a clean data-ingestion script, explicit train/evaluate commands, and automated metrics reporting.
