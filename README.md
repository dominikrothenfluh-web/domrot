# Replication: Eichholtz, Korevaar, Lindenthal and Tallec (2021), Amsterdam

Replicates the Amsterdam rows of Table 2 (1900-1979) and the Amsterdam parts of
Figures 1 and 2 of "The Total Return and Risk to Residential Real Estate",
*Review of Financial Studies* 34(8), 3608-3646, doi:10.1093/rfs/hhab042.

## Run
From the repository root: `Rscript main.R` (R 4.3.3, base R only).

## Structure
| File | Content | Output |
|---|---|---|
| `code/01_price_index.R` | repeat-sales price index (OLS) | `price_index.csv` |
| `code/02_yields.R` | gross yields, tax rates, net yields | `yields.csv` |
| `code/03_table_figures.R` | Table 2 and figures | `table2.tex`, `table2_replication.csv`, `figure1_gross_yields.pdf`, `figure2_real_returns.pdf` |
| `code/04_checks.R` | reconciliation and sensitivity checks | `checks.csv` |

All outputs are written to `output/`.

## Data
Source: the authors' replication repository,
https://github.com/thies/total-return-to-real-estate (commit 2d083e3, accessed 30.11.2026).

- `DataAmsRepeatSales.csv`, `DataAmsterdamInput.csv`, `AmsRPI.csv`: unmodified copies.
- `AmsMacro.csv`: columns Year, CPI, VacancyRate, TaxIndex, JordaBondYield
  extracted from the authors' `TimeSeriesAmsAnalysis.csv`. These series are taken
  as given and are not reconstructed here.

The rent price index used for the outlier filter, the 30% cost fraction and the
13% tax level used for the years before 1923 are also taken from the authors.
