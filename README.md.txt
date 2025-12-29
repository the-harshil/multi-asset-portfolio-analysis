# Multi-Asset Portfolio & Benchmark Analysis (India & US)

## Overview
This project performs a quantitative analysis of Indian and U.S. equities over the past 10 years, benchmarking portfolio performance against the NIFTY 50 and Dow Jones Industrial Average.

The analysis focuses on price trends, risk metrics, portfolio construction, and rebalancing strategies using Python.

## Key Features
- Historical price trend analysis
- Price normalization and benchmarking
- Volatility and correlation analysis
- Equal-weighted portfolio construction
- Risk–return scatter plots
- Efficient frontier using Monte Carlo simulation
- Buy-and-hold vs annual rebalancing strategy

## Data Source
- Yahoo Finance (via `yfinance`)
- Adjusted closing prices are used to account for dividends and stock splits

## Project Structure

multi-asset-portfolio-analysis/
│
├── notebooks/
│ ├── 01_data_collection.ipynb
│ ├── 02_price_and_return_analysis.ipynb
│ ├── 03_risk_and_volatility_analysis.ipynb
│ └── 04_portfolio_construction.ipynb
│
├── data/
│ └── raw_prices.csv
│
├── figures/
│ └── *.png
│
├── requirements.txt
└── README.md

## Methodology
- Daily returns computed from adjusted prices
- Annualization based on 252 trading days
- Portfolios constructed using equal weighting
- Benchmarks highlighted for comparison
- Rebalancing performed annually


## Key Insights
- Diversification improves risk-adjusted performance
- Equal-weighted portfolios behave differently from market-cap benchmarks
- Rebalancing helps control portfolio risk over time
- Outlier stocks (e.g., NVDA) can dominate scale and require separate analysis

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook
