# Methodology

How the Nigeria Banking and Macroeconomic Risk Monitoring workbook was built, and the rules applied at each stage.

## Working rules

1. **Raw data is never edited.** Each source is pasted unchanged into a `RAW_` sheet. All cleaning happens in `CLEAN_` sheets.
2. **Every change is logged.** The `Cleaning_Log` sheet records the issue, the number of rows affected, the action taken, the reason and an example.
3. **Missing means empty, not zero.** Dashes, `NIL`, `..` and unreadable entries become empty cells. A zero is treated as a real value unless the data shows it is a placeholder.
4. **Flag, do not silently delete.** Suspicious rows are flagged or cleared in the clean sheet only, with the original kept in the raw sheet.
5. **Check every step.** After each step, counts, minimums, maximums and spot values were compared with the source data.
6. **Association is not cause.** Correlations are reported with the number of observations and checked for stability.

## Stages

| Stage | Work |
|---|---|
| Inspect | Checked layout, headers, units, date ranges, missing-value markers and how values are stored in each of the 12 source files |
| Clean | Converted text-stored numbers and dates, handled missing markers, removed exact duplicates, cleared contradictory values, validated against the source |
| Aggregate | Averaged daily reserves and OBB rates to monthly values and recorded how many daily observations each month contains |
| Master tables | Built `MASTER_Monthly` (249 months) and `MASTER_Annual` (2007 to 2025) using `INDEX`/`MATCH` and `AVERAGEIFS` |
| KPIs | Defined eight KPIs in `KPI_Definitions` and calculated seven as live formulas |
| Analyse | Trend summary, charts, PivotTable of yearly averages, correlation analysis with period splits and a sensitivity test |
| Present | Interactive dashboard (PivotChart, slicers, KPI cards) and written risk interpretation |

## Key decisions

- **Interbank rates.** Only `OBB Rate` and `Call Rate` were kept, because other tenors stop between 2017 and 2025. OBB is the main interbank series. The CBN monthly call rate from the Money Market file is used for the call rate.
- **Zeros in rates.** Cleared where the data showed they were placeholders: policy rate before Dec 2006 (the older rate series holds values in those months), and interbank rows whose stated range is also zero.
- **Values contradicting their own range.** 45 interbank rows where the rate lay outside the stated range were cleared and flagged, because it cannot be known which field is wrong. Effect tested: monthly averages could shift by up to 1.4 points.
- **Exchange rate.** The IFEM series is the main monthly series (continuous 2004 to Apr 2021). The bureau de change rate is kept for comparison. Different series were not spliced.
- **CPI break.** The CPI base year changed in Jan 2025. Inflation is flagged by series, and trend, KPI comparison and correlation work use the old series (to Dec 2024).
- **Annual averages.** Annual values from monthly data are averages of monthly values, with a count of the months used. Years with fewer than 12 months are noted.
- **Sensitivity test.** Annual correlations were recalculated without 2009 and 2010 because those two years dominate bank-health results.

## Validation checks used

- `COUNT` of values in each cleaned column compared with an independent count from the source
- Minimum, maximum and spot values for named months
- Row counts after sorting and duplicate removal
- Date coverage: first and last month and the number of months between them
- Identity checks (for example gross reserves equals liquid plus blocked reserves)

One check caught a real error: a column left out of a sort so that its values sat against the wrong months. It was corrected and verified.

## Known limitations

See the Limitations section of the project `README.md` and the `Cleaning_Log` sheet (entry CL-043 is still open).
