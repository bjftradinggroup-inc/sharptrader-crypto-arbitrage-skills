# Volatility calculations

SharpTrader calculates indicators on the candles it collects per session, symbol and timeframe:
`get_indicator_values` (session, symbol, timeframe M1 … MN, indicator, parameters, count). `list_indicators` gives the
names and parameters. Useful here: `ATR`, `StdDev`, `ROC`, `BollingerBands`, `Chop`, `Hurst`, `ZigZag`, `Donchian`.
Read the result's `warnings`: candle collection off for that timeframe, no or too few candles, quotes disconnected,
newest bar still forming. With such a warning the figure is UNKNOWN or partial - say so.

Prefer the venue that will be traded (the slow session for Latency, both legs for Hedge). Public klines of the exchange
are an alternative when SharpTrader has no candles (`data-rules.md`).

## Measures

| Measure | How | Use |
|---|---|---|
| ATR(n) on M1 / M5 / H1 | `get_indicator_values` indicator `ATR` - call `list_indicators` with `ATR` first for its exact parameters (a `mode` choice and `lookbackPeriods`, default 14) | typical range per bar, in price |
| ATR % | ATR / close x 100 (each value comes with its bar's close) | comparable across coins |
| Realised volatility | per-bar returns: `ROC` with `lookbackPeriods` 1 over `count` N bars (percent change per bar; check its `mode` in `list_indicators`), then stdev of those returns x sqrt(bars per year); or the same from public klines with ln(C_t / C_t-1). `StdDev` alone is the deviation of prices, not of returns | annualised: 525 600 one-minute bars, 8 760 hourly, 365 daily (crypto trades every day) |
| Intraday range | (high - low) / open of D1 bars | daily movement |
| Volatility of volatility | stdev of ATR % across days | stability of conditions |
| Spikes | bars with range > 4 x median range | event risk; check `get_news` |
| Price gaps | a bar's open minus the previous bar's close, beyond 2 x median range | data gaps or real jumps |

Annualisation uses the bars per year above; never the Forex 252-day year.

## What volatility means for each strategy

- **Latency**: gaps between a fast and a slow venue open when the fast price moves faster than the slow one updates.
  More movement per second = more and larger gaps, but also more adverse selection when the slow venue has already
  moved. What matters is the **size of the gap relative to round-trip costs** and how long it lasts
  (`latency-optimization.md`), not volatility alone.
- **Hedge**: volatility widens the difference between venues, and moves the unhedged leg while the second leg is not
  filled. Unhedged risk per second ~ `price x sigma_per_second x sqrt(seconds unhedged)`.

## Ranking score (scanner)

Combine, per instrument and venue, only measured inputs (missing input = no score, show UNKNOWN):

```
edge_proxy   = median gap or ATR%(1 min) in bps          (opportunity)
cost         = round_trip_cost_bps at the intended size    (liquidity-calculations.md)
reliability  = share of samples with fresh quotes, no reconnects in the session log
score        = (edge_proxy - cost) x reliability            only when edge_proxy > cost
```
Sort by score; show the inputs next to it so the user can see why. Never rank on volatility alone.
