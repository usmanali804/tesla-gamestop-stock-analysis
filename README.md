# Extracting and Visualizing Stock Data (Tesla & GameStop)

This project extracts historical share price and quarterly revenue data for **Tesla (`TSLA`)** and **GameStop (`GME`)**, cleans the scraped revenue tables, and visualizes each company's historical share price alongside its quarterly revenue using Matplotlib.

## Project Structure

```text
Project-1/
├── data/
│   ├── tesla_stock_data.csv        # TSLA historical daily stock prices (yfinance)
│   ├── tesla_revenue.csv           # Tesla cleaned quarterly revenue (USD millions)
│   ├── gme_stock_data.csv          # GME historical daily stock prices (yfinance)
│   └── gme_revenue.csv             # GameStop cleaned quarterly revenue (USD millions)
├── notebooks/
│   └── Revenue Data and Building a Dashboard.ipynb
├── reports/
│   └── figures/
│       ├── tesla_stock_revenue.png # Tesla share price & revenue chart
│       └── gme_stock_revenue.png   # GameStop share price & revenue chart
├── requirements.txt
└── README.md
```

## Datasets

| File | Rows | Date Range | Columns | Source |
| --- | ---: | --- | --- | --- |
| `data/tesla_stock_data.csv` | 4,151 | 2010-06-29 to 2026-12-29 | `Date`, `Open`, `High`, `Low`, `Close`, `Volume`, `Dividends`, `Stock Splits` | Yahoo Finance via `yfinance` (`TSLA`, `period="max"`) |
| `data/tesla_revenue.csv` | 53 | 2009-06-30 to 2022-09-30 | `Date`, `Revenue` | [IBM Skills Network Tesla Revenue HTML](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm) |
| `data/gme_stock_data.csv` | 6,259 | 2002-02-13 to 2026-12-29 | `Date`, `Open`, `High`, `Low`, `Close`, `Volume`, `Dividends`, `Stock Splits` | Yahoo Finance via `yfinance` (`GME`, `period="max"`) |
| `data/gme_revenue.csv` | 62 | 2005-01-31 to 2020-04-30 | `Date`, `Revenue` | [IBM Skills Network GameStop Revenue HTML](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/stock.html) |

## Notebook Overview

`notebooks/Revenue Data and Building a Dashboard.ipynb` covers the following steps (all cells executed cleanly in sequence):

1. **Setup & Graphing Function**: Imports dependencies (`yfinance`, `pandas`, `requests`, `BeautifulSoup`, `matplotlib`) and defines `make_graph(stock_data, revenue_data, stock)` to plot share price (through `2021-06-14`) and quarterly revenue (through `2021-04-30`).
2. **Question 1**: Extracts full historical `TSLA` stock data with `yfinance`, resets the index, and previews the first 5 rows.
3. **Question 2**: Web-scrapes Tesla quarterly revenue using `requests` and `BeautifulSoup`, removes `$` and `,` characters, drops null/empty rows, and previews the last 5 rows.
4. **Question 3**: Extracts full historical `GME` stock data with `yfinance`, resets the index, and previews the first 5 rows.
5. **Question 4**: Web-scrapes GameStop quarterly revenue using `requests` and `BeautifulSoup`, removes `$` and `,` characters, drops null/empty rows, and previews the last 5 rows.
6. **Question 5**: Plots Tesla's historical share price and revenue via `make_graph`.
7. **Question 6**: Plots GameStop's historical share price and revenue via `make_graph`.

## Visualizations

### Tesla — Historical Share Price & Revenue
![Tesla Historical Share Price and Revenue](reports/figures/tesla_stock_revenue.png)

### GameStop — Historical Share Price & Revenue
![GameStop Historical Share Price and Revenue](reports/figures/gme_stock_revenue.png)

> Note: Per the assignment's `make_graph` definition, the plotted share price is filtered to `<= 2021-06-14` and revenue to `<= 2021-04-30`.

## Setup & Reproduction

1. Create and activate a virtual environment (or use an existing Python 3.13 environment with Jupyter):

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Run the notebook interactively in JupyterLab:

   ```bash
   jupyter lab "notebooks/Revenue Data and Building a Dashboard.ipynb"
   ```

   Or execute all cells headless from the command line:

   ```bash
   jupyter nbconvert --to notebook --execute --inplace "notebooks/Revenue Data and Building a Dashboard.ipynb"
   ```

## Attribution

Based on the IBM Developer Skills Network lab *"Extracting and Visualizing Stock Data"* (authors: Joseph Santarcangelo and Azim Hirjani).
