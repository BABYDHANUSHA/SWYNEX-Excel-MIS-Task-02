# Task 2 — Operations Reporting (Simulated)

## Deliverables
- `Task2_Operations_Reporting_Workbook.xlsx` — dashboard, cleaned data, formulas, validation log, README, and data dictionary.
- `Operations_PowerQuery.m` — Power Query M transformation script.
- The three original CSV inputs are included unchanged in the ZIP for reproducibility.

## What was built
- Standardized date and numeric types; preserved record IDs and team names as text.
- Formula columns: variance (`Actual - Target`), achievement (`Actual / Target`), and cost per actual (`Cost / Actual`, blank when actual is zero).
- Dashboard KPIs and a team-level Actual vs Target chart.
- Validation evidence for normal input, missing required input, and negative numeric constraints.

## Validation performed on supplied data
- 160 records; 160 unique record IDs.
- 0 blank values across the six input columns.
- 0 duplicate full rows and 0 duplicate record IDs.
- 0 unparseable dates; date range 2026-01-01 through 2026-05-30.
- 0 negative values in target, actual, or cost.
- Team counts: Operations 53, Sales 55, Support 52.

## Assumptions and limitations
- One row is treated as one synthetic reporting record.
- Variance is Actual minus Target; positive means above target.
- Achievement is Actual divided by Target; zero target returns blank.
- The source dictionary does not state the currency or unit for `cost`, so the workbook does not apply a currency symbol.
- Data is synthetic practice data, not real client or production information.
- Power Query M has a placeholder source path; replace `C:\YOUR_FOLDER\practice-data.csv` with the actual file path before refreshing in Excel.
