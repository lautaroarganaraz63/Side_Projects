# Golden Cross / Death Cross Detector with Backtest

[Español](README_ES.md)

Python notebook that detects Golden Cross (bullish) and Death Cross (bearish) signals for any stock ticker using two user-defined Simple Moving Averages (SMA), and tests what would have happened by trading those signals compared to simply buying and holding.

## What it does
- Downloads daily prices with `yfinance` (2022-01-01 to 2026-01-01)
- Validates the inputs (ticker, SMA values) and handles errors with `try/except`
- Calculates two SMAs and detects the crossovers
- Plots price, both SMAs and every signal
- Backtests a simple strategy and compares it with buy & hold

## Signals
- **Golden Cross:** the short SMA crosses above the long SMA
- **Death Cross:** the short SMA crosses below the long SMA

## Backtest method
- Long only: buy on a Golden Cross, sell on a Death Cross
- Before the first Golden Cross the strategy stays out of the market
- The signal is confirmed with the day's close, so the position starts the **next** day (`shift(1)`) to avoid look-ahead bias
- Daily returns (`pct_change`) are multiplied by the position and compounded (`cumprod`)
- Strategy and buy & hold are compared over the same period, starting on the first day both SMAs are available

## Results
| Ticker | SMAs | Strategy | Buy & Hold | Trades |
|---|---|---|---|---|
| KO | 20 / 50 | 13.1% | 31.1% | 11 |

On this ticker and period, the strategy underperformed buy & hold. This is a common outcome for moving-average crossovers: they react late, and in sideways markets they generate false signals.

## Limitations
- One asset and one period: 11 trades are not enough to conclude whether the strategy works
- No commissions, slippage or taxes. With 11 round trips, real costs would lower the strategy's result further
- Always fully invested or fully out, no position sizing
- Past performance does not predict future results
- Educational project, not investment advice

## Libraries
`yfinance`, `pandas`, `numpy`, `matplotlib`

## How to run
1. Requires Python 3.12+
2. `pip install -r requirements.txt`
3. Open `Golden_Cross.ipynb` in Jupyter (or `Golden_Cross_ES.ipynb` for the Spanish version)
4. Run all cells and answer the prompts

## Inputs
| Input | Description |
|---|---|
| Ticker | Any valid ticker (e.g. AAPL, AMZN) |
| Lower SMA | Short moving average period (e.g. 20) |
| Higher SMA | Long moving average period (e.g. 50) |
