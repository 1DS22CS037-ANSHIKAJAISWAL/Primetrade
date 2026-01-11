# Trader Behavior vs Market Sentiment Analysis

This project analyzes the relationship between trader behavior and market sentiment (Fear & Greed) using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

## Objective
To understand how profitability, trading volume, and risk exposure change under different market sentiment conditions and identify behavioral patterns that can inform smarter trading strategies.

## Project Structure
ds_anshika_jaiswal/
├── notebook_1.ipynb
├── csv_files/
│   ├── historical_data.csv
│   ├── fear_greed_index.csv
├── outputs/
│   ├── avg_pnl_by_sentiment.png
│   ├── win_rate_by_sentiment.png
│   ├── daily_trade_volume_distribution.png
│   └── avg_trade_size_distribution.png
├── ds_report.pdf
└── README.md

## Methodology
- Cleaned and preprocessed raw trade and sentiment data
- Aggregated trade-level data to daily granularity
- Merged daily sentiment with daily trading metrics
- Performed exploratory data analysis and visualization

## Key Insights
- Greed phases show higher trade volume and risk-taking
- Fear phases demonstrate higher consistency in profitability
- Sentiment-aware strategies can improve risk-adjusted performance

## Tools Used
- Python (Pandas, NumPy)
- Matplotlib & Seaborn
- Google Colab

## Notes
All analysis was performed in Google Colab. Notebook links are shared with view access as per assignment instructions.
https://colab.research.google.com/drive/1VOQ78z3KceMaT2z3RH8fmHL4e6jDNL3G?usp=sharing
