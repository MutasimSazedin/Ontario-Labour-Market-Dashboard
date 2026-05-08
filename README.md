# Ontario Labour Market Dashboard

Power BI dashboard analyzing Ontario labour market data, including employment distribution across Goods-producing and Services-producing subsectors and derived rural labour force trends.

## Project Overview

This project uses the provided Excel workbook as the source data and presents the results in an interactive Power BI report. The dashboard focuses on:

- Ontario employment distribution by industry subsector
- Year-over-year changes in Services-producing subsector employment shares
- Five-year CAGR calculations for selected employment proportions
- Rural Ontario labour force estimates derived from Ontario minus CMA totals
- Rural unemployment and participation rate trends

## Files

- `Mutasim_Sazedin_LF_Dashboard.pbix` - Power BI dashboard file
- `Power BI Dashboard SEO Assignment 2026.xlsx` - source workbook
- `Mutasim_Sazedin_LF_README.pdf` - project documentation
- `ReadMe.docx` - editable project documentation
- `Task Breakdown.docx` - assignment task breakdown

## Methods

The data was imported, cleaned, and modeled in Power BI. Date fields were standardized, helper columns such as Year and Month-Year were created, and a Month-Sort column was added to preserve chronological sorting.

Rural Ontario values were estimated using:

```text
Rural = Ontario - CMA
```

DAX measures were used for employment proportions, year-over-year percentage change, five-year CAGR, unemployment rate, and participation rate. The report includes KPIs, slicers, tables, and multiple chart types for interactive exploration.
