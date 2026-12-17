# Bitcoin Sentiment & Trader Performance Analysis

Exploratory data analysis studying how Bitcoin market sentiment (Fear & Greed Index) relates to Hyperliquid trader execution, position sizing, and realized PnL.

## Overview

The notebook aligns daily Bitcoin Fear & Greed Index scores with historical Hyperliquid trade records, cleans and aggregates trading metrics, and compares trader behavior and profitability across sentiment regimes (`Extreme Fear`, `Fear`, `Neutral`, `Greed`, `Extreme Greed`).

## Files

```
├── bitcoin_sentiment_trader_analysis.ipynb   data cleaning, merging, EDA, and visualizations
├── historical_data.csv                       raw historical Hyperliquid trade records
├── fear_greed_index.csv                      daily Bitcoin Fear & Greed Index dataset
├── cleaned_data.csv                          merged and cleaned dataset produced by the notebook
├── requirements.txt
└── LICENSE
```

## Setup and usage

```bash
git clone https://github.com/AmanSharma712-cloud/bitcoin-sentiment-trader-analysis.git
cd bitcoin-sentiment-trader-analysis
pip install -r requirements.txt
```

Open `bitcoin_sentiment_trader_analysis.ipynb` in Jupyter Notebook or JupyterLab and run all cells.
