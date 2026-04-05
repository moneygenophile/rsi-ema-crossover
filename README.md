# RSI + EMA Crossover Indicator
**TradingView Pine Script v6**

## What it does
Combines EMA crossover with RSI filter to generate buy/sell signals.

- BUY: EMA 9 crosses above EMA 21 + RSI < 70
- SELL: EMA 9 crosses below EMA 21 + RSI > 30

## Settings
| Parameter | Default |
|-----------|---------|
| Fast EMA | 9 |
| Slow EMA | 21 |
| RSI Length | 14 |
| Overbought | 70 |
| Oversold | 30 |

## Best timeframes
1D, 4H, 1H
