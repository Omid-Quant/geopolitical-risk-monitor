# Geopolitical Risk Monitor

An interactive, single-file HTML dashboard visualizing monthly geopolitical risk (Caldara & Iacoviello GPR), Brent crude oil prices, and the S&P 500 index from 2000 to 2024.

![Dashboard preview](preview.png)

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

## Usage

This is a **zero-dependency, single-file** dashboard. No build step, no server required.

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/geopolitical-risk-dashboard.git
cd geopolitical-risk-dashboard

# Open directly in browser
open index.html
# or
python -m http.server 8000   # then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Push `index.html` to the `main` branch of a GitHub repo
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Your dashboard will be live at `https://YOUR_USERNAME.github.io/geopolitical-risk-dashboard/`

## Updating the Data

To update with fresh data, replace the `RAW` array inside the `<script>` block in `index.html`. Each entry follows the format:

```js
['YYYY-MM', gpr_index, gpr_act, brent_usd, sp500_close],
```

## License

MIT — free to use, adapt, and share.
