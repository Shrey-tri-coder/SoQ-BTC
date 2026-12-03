# Donchian Breakout Trend-Following Strategy on Bitcoin

A rule-based **long / short** trend-following strategy on daily BTC data (2019–2023): enter on 40-day Donchian Channel breakouts only when trend, trend-strength, momentum and volume filters all agree, and exit on a volatility-scaled ATR trailing stop.

Summer of Quant, Quant Community IIT Bombay (with Jane Street) · Jun – Jul 2025 · Shreyansh Tripathi

## Rules

| | Long | Short |
| --- | --- | --- |
| Breakout | Close above the previous 40-day Donchian high | Close below the previous 40-day Donchian low |
| Regime filter | Close above the 200-day SMA | Close below the 200-day SMA |
| Trend strength | ADX(14) > 25 **and** rising | ADX(14) > 25 **and** rising |
| Momentum | RSI(14) > 50 | RSI(14) < 50 |
| Volume | Volume > 1.5 × its 20-day EMA | Volume > 1.5 × its 20-day EMA |
| Exit | Close below an ATR(14) × 1.8 trailing stop, or a 10% hard stop | Mirror image |

Stacking four confirmations on top of the breakout trades rarely, but avoids most whipsaws in range-bound markets. The ATR stop widens in volatile regimes and tightens in calm ones, so losers are cut early while winners run.

## Backtest (daily BTC 2019–2023, $1,000 starting capital, compounding)

| Metric | Value |
| --- | --- |
| Trades | 14 (7 wins, 7 losses) |
| Win rate | 50% |
| Net profit | $1,550.26 (+155%) |
| Average win / average loss | $361.58 / −$140.12 (payoff ratio 2.58) |
| Profit factor | 2.58 |
| Expectancy | $110.73 per trade |
| Largest win / loss | $825.44 / −$232.13 |
| Maximum drawdown | 32.71% |
| Holding time | 24 days on average, 83 days maximum |

With a payoff ratio of 2.58, the break-even win rate is 1 / (1 + 2.58) ≈ 28%, so the 50% hit rate leaves a wide margin.

**Honest caveats**
- **Buy-and-hold returned 325.63%** over the same period, about twice the strategy's return. 2019–2023 contained a strong bull run, and a strategy that sits in cash most of the time gives up much of that.
- **14 trades is a small sample.** The win rate and profit factor have wide uncertainty, and the reported Sharpe ratio (7.08, see `report.pdf`) should not be read as stable.
- The strategy was later scored by the organisers on a hidden out-of-sample dataset; that score is not available here.

## Run it

```bash
pip install -r requirements.txt
python main.py
```

`main.py` expects `BTC_2019_2023_1d.csv` (daily OHLCV) and the `backtester` module supplied by the Summer of Quant organisers in the same folder; neither is redistributed here. The strategy logic (`process_data`, `strat`) is self-contained and can be plugged into any backtester that reads a `signals` column (+1 long / −1 short / 0 hold).

## Files

```
main.py      indicators (pandas_ta) and the signal-generation loop
report.pdf   strategy report with the full backtest statistics
```
