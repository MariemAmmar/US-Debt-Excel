# US Debt Tracker

## Project Overview
A financial analytics engagement that ingests daily US federal debt series (`Record Date`, `Debt Held by the Public`, `Intragovernmental Holdings`, `Total Public Debt Outstanding`), performs time-series cleaning and reshaping, computes historical growth and seasonal metrics, and produces short-term forecasts for publicly held debt. Deliverables include cleaned datasets, pivot-based aggregations, visualizations, and a concise narrative interpretation of results.

## Objectives
- Compute year-over-year percentage change for debt series using consistent year-end snapshots.
- Identify months that historically show the largest and smallest increases in total public debt.
- Produce a 3–5 year short-term forecast for `Debt Held by the Public`.
- Deliver visualization-ready outputs and a concise narrative for business stakeholders.

## Dataset
- Structure: Daily time-series with three numeric series per date: `Debt Held by the Public`, `Intragovernmental Holdings`, `Total Public Debt Outstanding`.
- Coverage: Multiple decades (daily granularity); earlier years contain irregular nulls, later years have consistent reporting.
- Notes:
  - Raw values are large (trillions); dataset originally in a wide format requiring transposition to create one row per date.
  - Some fields contained textual `"null"` values that required replacement and numeric conversion.

## KPIs & Metrics
- Yearly debt percentage increase (per series)
  - Calculation: `(YearEndValue_current - YearEndValue_prior) / YearEndValue_prior * 100`
- Monthly average increase in `Total Public Debt Outstanding`
  - Aggregated average month-to-month increases across historical years (detects seasonality)
- Projected `Debt Held by the Public`
  - Yearly point forecasts (3–5 years) based on yearly maxima
- Supporting metrics: year-end maxima, `YEAR()` / `MONTH()` extraction, `MAX`, `AVERAGE`

## Methodology
1. Preserve raw data; operate on a copy labeled `cleaned data`.
2. Reshape: use `TRANSPOSE()` to move wide layout (many date columns) into a long, row-based time-series.
3. Clean:
   - Replace textual `"null"` entries with blanks and convert to numeric.
   - Format numeric display (commas, non-scientific) for readability (no change to stored values).
4. Extract year-end snapshots:
   - Select final reported date per year to ensure consistent annual comparisons.
5. Compute year-over-year percent changes using year-end snapshots.
6. Monthly seasonality analysis:
   - Pivot by `MONTH()` and compute `AVERAGE` to identify months with high/low average increases.
7. Forecasting:
   - Use exponential smoothing (`FORECAST.ETS()` / Forecast Sheet) on yearly maxima of `Debt Held by the Public`.
   - Anchor references when copying formulas (use `$` or `F4`) and project out 3–5 years.
8. Visualize:
   - Line charts for trends and forecasts, column/bar charts for monthly averages, and area charts for projected trajectories.
9. Annotate results with business-context hypotheses (e.g., fiscal events, holiday spending, pandemic impacts).

## Dashboard / Analysis Features
- Year-over-year percent change chart (line) for `Total Public Debt Outstanding`.
- Monthly seasonality chart (column/bar) showing average increases by month.
- Forecast chart (line/area) with historical `Debt Held by the Public` and 3–5 year forecast overlay.
- Supporting tables:
  - Year-end snapshot table: `Year`, `Debt Held by the Public`, `Intragovernmental Holdings`, `Total Public Debt Outstanding`, `% Change`.
  - Pivot summary by month: `Month`, `Average Increase`.
- Narrative summary section contextualizing major spikes and model assumptions.

## Key Insights
- Yearly growth
  - Historical non-exception years show mid-single-digit percent annual increases for `Total Public Debt Outstanding`.
  - Pronounced spike in 2020 aligned with fiscal responses to the pandemic (large fiscal outlays).
- Seasonal pattern
  - Higher average debt increases: November, December, January — likely tied to late-year fiscal flows and consumer spending.
  - Lower average increases: April–July — spring/summer trough with fewer major spending events.
- Short-term projection
  - Exponential smoothing projects continued multi-trillion-dollar growth in `Debt Held by the Public` over the next 3–5 years.
  - Forecasts are trend-based and sensitive to macroeconomic policy, fiscal events, and shocks.

## Tools & Technologies
- Microsoft Excel:
  - Data reshaping: `TRANSPOSE()`
  - Time extraction: `YEAR()`, `MONTH()`
  - Aggregation: PivotTables (`MAX`, `AVERAGE`)
  - Forecasting: `FORECAST.ETS()` / Forecast Sheet
  - Charting: Line, Column/Bar, Area, PivotCharts
- Techniques: data wrangling, null handling (`Find & Replace`), anchored cell references (`F4`), pivot-based aggregation

## Skills Demonstrated
- Time-series data wrangling and reshaping
- Data cleaning and missing-value handling
- Aggregation and pivot-based seasonal/annual summaries
- Computation of year-over-year percentage change and monthly averages
- Short-term forecasting using exponential smoothing and basic sensitivity checks
- Visualization and concise narrative reporting for business stakeholders
- Translating analytical outputs into testable hypotheses and next-step recommendations

## Business Recommendations & Next Steps
- Integrate macroeconomic drivers into a multivariate forecasting framework (GDP, unemployment, interest rates) to model debt drivers.
- Validate forecasts with alternative approaches (ARIMA, Prophet, multivariate regression) implemented outside Excel for robustness.
- Automate data ingestion and year-end snapshot extraction to maintain a rolling forecast and enable monthly monitoring.
- Provide scenario analysis for policy changes, major fiscal interventions, or macro shocks to quantify potential debt trajectories.

## Deliverables
- Cleaned workbook with raw + cleaned sheets.
- Pivot tables and pivot charts for monthly/annual aggregations.
- Visualizations: year-over-year trend chart, monthly seasonality chart, forecast chart.
- Executive summary with hypotheses and recommended next analytic steps.
