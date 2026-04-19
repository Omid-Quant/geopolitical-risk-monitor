# Geopolitical Risk Monitor

An interactive, single-file HTML dashboard visualizing monthly geopolitical risk (Caldara & Iacoviello GPR), Brent crude oil prices, and the S&P 500 index from 2000 to 2024.

## Features

- **Four time series** — GPR Index, GPR Act sub-index, Brent crude (USD/bbl), S&P 500
- **Interactive controls** — toggle individual series on/off, select time range (5Y / 10Y / 15Y / All)
- **Normalize mode** — re-index all series to 100 at the start of the selected window for co-movement analysis
- **Custom tooltip** — hover any point to see all active series values for that month
- **Correlation matrix** — Pearson correlations computed live on the visible date range
- **GPR histogram** — distribution of monthly GPR values across the full sample
- **Key events timeline** — annotated list of major geopolitical and economic shocks

## Data Sources

| Series | Source |
|---|---|
| GPR Index / GPR Act | Caldara & Iacoviello (2022), *American Economic Review* — [matteoiacoviello.com/gpr.htm](https://www.matteoiacoviello.com/gpr.htm) |
| Brent Crude (USD/bbl) | U.S. Energy Information Administration (EIA) |
| S&P 500 (monthly close) | Federal Reserve Bank of St. Louis (FRED) |

> **Note:** The values embedded in this dashboard are representative monthly figures used for illustrative purposes. For research use, download the official series directly from the sources above and replace the `RAW` array in `index.html`.

## Citation

If you use the GPR data in research, please cite:

> Caldara, D. and Iacoviello, M. (2022). "Measuring Geopolitical Risk." *American Economic Review*, 112(4): 1194–1225.


