# 20/50 EMA Crossover Backtest

## Overview

This project evaluates a simple 20-day and 50-day Exponential Moving Average (EMA) crossover strategy using historical stock price data.

The purpose of the project is to understand how a basic trend-following strategy performs on historical data and to identify its strengths and limitations.

## Strategy

The strategy follows two simple rules:

- **Buy:** When the 20-day EMA crosses above the 50-day EMA.
- **Sell:** When the 20-day EMA crosses below the 50-day EMA.

Each buy followed by a sell is treated as one completed trade.

## Data

- **Instrument:** Reliance Industries
- **Symbol:** RELIANCE.NS
- **Timeframe:** Daily
- **Testing Period:** 29 August 2025 – 28 August 2026
  
RELIANCE | 1 | 0% | Do not trade yet

## Results

| Metric | Result |
|---|---:|
| Total Trades | 1 |
| Winning Trades | 0 |
| Win Rate | 0% |
| Largest Winner | N/A |
| Largest Loser | -5.39% |

## Completed Trade

| Trade | Entry Date | Entry Price | Exit Date | Exit Price | P&L |
|---|---|---:|---|---:|---:|
| 1 | 7 May 2026 | 1436.20 | 13 May 2026 | 1358.80 | -5.39% |

## Conclusion

Based on this 12-month test, I would not be comfortable using the strategy with real money yet. It produced only one completed trade, which resulted in a 5.39% loss.

However, one trade is too small a sample to make a strong judgement about the strategy's long-term performance.

A major limitation of moving-average crossover strategies is that EMAs are lagging indicators. This can cause entries and exits to occur after a significant part of a price movement has already happened.

The strategy is more likely to work during clear and sustained trends, while sideways or choppy markets can lead to weaker results.

A longer testing period and testing across multiple stocks would be useful before drawing stronger conclusions.

## Project Structure

```text
ema-crossover-backtest/
├── README.md
├── trade_log.xlsx
└── screenshots/
    ├── fullchart.png
    └── trade.png
