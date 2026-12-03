# Liquidity calculations

SharpTrader's MCP gives top-of-book prices (strategy live values) and spreads, not order book depth or traded volume.
Depth and volume come from the exchange's public market data (`data-rules.md`) or stay UNKNOWN. Every number carries
its source, venue, symbol and UTC timestamp.

## Inputs

| Input | Source |
|---|---|
| Best bid/ask, spread | `get_strategy_instruments` `live: true` (`CurrBidSlow`, `CurrAskSlow`, `CurrSpreadSlow`, … ; Hedge `CurrSpread1/2`) sampled several times; or public ticker |
| Order book levels (price, size) | public depth endpoint of the exchange, both sides, at least the size you trade x 5 |
| 24 h / 7 d traded volume | public ticker / candles (`get_indicator_values` gives indicators, not raw volume; public klines do) |
| Recent fills of the strategy | `get_order_history` (`slippageOpen`, `slippageClose`, `filledVolume`) |

## Spread

```
mid = (bid + ask) / 2
spread_bps = (ask - bid) / mid x 10 000
```
Sample over time (at least 20 readings spread over the period you judge): report median and p90, not one reading.
Spread stability = p90 / median (close to 1 = stable; above 3 = spikes).

## Depth and slippage for size Q

Walk the book from the best price, consuming size until Q is filled:

```
VWAP_buy(Q)  = sum(price_i x take_i) / Q      over ask levels
VWAP_sell(Q) = sum(price_i x take_i) / Q      over bid levels
impact_buy_bps  = (VWAP_buy(Q)  - best_ask) / mid x 10 000
impact_sell_bps = (best_bid - VWAP_sell(Q)) / mid x 10 000
round_trip_cost_bps = spread_bps + impact_buy_bps + impact_sell_bps + 2 x taker_fee_bps
```
- If the book's listed size runs out before Q: liquidity is insufficient at Q - say how much was available.
- Depth within x bps: `depth_bid(x) = sum of bid sizes with price >= mid x (1 - x/10 000)` (same for asks). Report
  depth at 10 bps and 50 bps in USD.
- Imbalance: `(depth_bid(x) - depth_ask(x)) / (depth_bid(x) + depth_ask(x))`, between -1 and 1.
- SharpTrader's Latency `usedPrice = VWAP_VOLUME` computes the same VWAP for the row's `Lots` on the slow venue's
  book, so its differences already include the impact of the order size.

## Maximum recommended order size

The largest Q whose `impact_bps` on the **thinner side** stays below a budget, typically one third of the expected
edge per trade:

```
Q_max = max Q such that impact_buy_bps(Q) <= budget and impact_sell_bps(Q) <= budget, on every venue of the trade
```
For a Hedge pair, compute it on both legs at their own books and take the smaller (in coins).

## Stressed liquidation

Exit must work when it matters. Estimate the cost of closing the whole position Q when depth falls to a fraction of
today's (use the worst hour's depth in the sample, or 30 % of the median when no history exists - say which):

```
stress_exit_cost_bps = impact at Q against the stressed book + spread at its p90
```
If the stressed book cannot absorb Q, the instrument fails the liquidity safety test at that size.

## Volume quality

Reported 24 h volume can be inflated. Cross-check:
- `volume_24h_usd / (depth_50bps_usd x 2)` - very high ratios (thousands) with a thin book are suspicious;
- trade count and average trade size (public trades), not just volume;
- volume concentrated in a few minutes of the day.
State the doubt; never drop a check because the reported volume is large.

## Exclusion rules (any one excludes the instrument at the intended size)

- not tradable through the user's sessions (no session, no permission, symbol missing in the session);
- depth on either side cannot fill the intended size within the impact budget;
- median spread above the expected edge per trade;
- stale or gappy data: ticks older than the strategy's `MaxDelay` during normal hours, or gaps in candles;
- frequent abnormal gaps (price jumps above 5 x ATR(1 min) not followed by trading at the new level);
- one leg only (Hedge) - both legs must pass.
