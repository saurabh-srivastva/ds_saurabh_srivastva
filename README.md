# Trader Behavior vs Market Sentiment Analysis

## Overview
This project analyzes the relationship between trader behavior and market sentiment using historical trading data and the Bitcoin Fear & Greed Index. The objective is to understand how profitability, risk, trading activity, and capital efficiency vary across different market sentiment regimes.

The analysis focuses on identifying behavioral patterns, inefficiencies, and performance disparities that can inform smarter trading strategies in Web3 markets.

---

## Datasets Used

### 1. Historical Trader Data (Hyperliquid)
Contains detailed trade-level information including:
- Account address
- Execution price
- Trade size (USD and tokens)
- Trade direction (Buy/Sell)
- Closed PnL
- Fees
- Timestamps

### 2. Bitcoin Fear & Greed Index
Provides daily market sentiment labels:
- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

> Note: The sentiment dataset does not temporally overlap with the trade dataset. Trades without a matching sentiment date are categorized as `Unknown` to preserve data integrity.

---

## Project Structure



ds_<candidate_name>/
│
├── notebook_1.ipynb # Main Google Colab notebook (EDA & analysis)
├── csv_files/
│ └── merged_trader_sentiment.csv
├── outputs/
│ └── *.png # All charts and visual outputs
├── ds_report.pdf # Final summarized insights
└── README.md # Project documentation


---

## Key Analysis Performed

- Average trader PnL by market sentiment
- Percentage of profitable trades
- Trade size distribution (log scale)
- Risk-adjusted performance (PnL / Size USD)
- Trading activity over time
- PnL distribution across all trades
- Performance comparison between top 5% traders and the rest

---

## Key Insights

- Trader performance follows a power-law distribution, with a small subset of traders capturing most profits.
- Extreme Greed periods show the highest absolute and risk-adjusted returns.
- Extreme Fear suppresses both profitability and capital efficiency.
- Overtrading correlates with underperformance due to fees and increased volatility.
- Risk-adjusted metrics provide a more reliable measure of trading skill than raw PnL.

---

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

## How to Run

1. Open `notebook_1.ipynb` in Google Colab  
2. Upload the provided datasets  
3. Run the notebook top-to-bottom  

All visual outputs will be saved in the `outputs/` directory.

---

## Author
**Saurabh Srivastva**  
Junior Data Scientist – Trader Behavior Insights Assignment