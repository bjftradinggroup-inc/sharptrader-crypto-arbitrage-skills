# Risk calculations

## What SharpTrader shows and what it does not

| Item | Source | Note |
|---|---|---|
| Balance, equity, gain since initial equity | `list_sessions` (`balance`, `equity`, `gain`, `gainPercent`) | only while the session's trading connection is connected; otherwise UNKNOWN |
| Open positions | `get_orders` `state: open` (all sessions or one) | volume in the connector's units (`exchange-connectors.md`) |
| Unrealised PnL | the open orders' `profit` | SharpTrader's estimate at the current quotes |
| Realised PnL, drawdown of closed trades | `get_performance` (`netProfit`, `maxDrawdown`), `get_order_history` | fees often not recorded (`performance-calculations.md`) |
| Strategy PnL this run, equity manager | `list_strategies` (`pnl`, `equityManager`) | |
| Protections in force | `get_strategy_settings` | `EnableEquityControl`, `MaxAccumulatedLots`, `MaxDelay`, `MaxErrors`, `equityManager*`, Hedge `VolumeLimit*`, `MaxDealsAtTheSameTime`, `MaxLotSizeTotal` |
| Margin, margin ratio, leverage in use, liquidation price | **not exposed** | ask the user, or UNKNOWN |
| Funding paid/received | **not exposed** (`swap` is usually 0 for crypto) | estimate from public funding rates, labelled as an estimate |

## Exposure

Per session and coin, from open orders:

```
signed coins = +coins for BUY, -coins for SELL      (coins per contract-specs.md)
net coins (portfolio) = sum over sessions of signed coins of the same base asset
gross exposure (USD) = sum |coins| x price          net exposure (USD) = |net coins| x price
concentration = largest single coin's gross exposure / total gross exposure
```
- A Hedge strategy's legs should net to about zero per pair (`hedge-optimization.md`); a Latency strategy holds
  directional positions for seconds to minutes - its exposure is normal while positions are young, a problem when
  positions outlive `OrderLifeTime` or stack up past `MaxAccumulatedLots`.
- Correlation: BTC, ETH and most alts fall together in a sell-off. Treat a long BTC and a long ETH as the same
  direction when judging net exposure; do not net a long BTC against a short ETH as "hedged".

## Stress

```
loss at move k = net exposure (USD) x k / 100           k = 1, 3, 10 %
unhedged loss  = unmatched coins x price x k / 100
```
For leveraged positions, a 1 / leverage move against a leg approaches its liquidation (before fees and maintenance
margin): with 20x, about 5 %. Say this only as an approximation, and only with the leverage the user confirmed.

## Drawdown

From closed trades in close-time order: equity_t = cumulative net; drawdown_t = peak_t - equity_t; report max, current
and the longest time below a peak. `get_performance` gives `maxDrawdown` of closed trades; add unrealised PnL of open
positions for the current drawdown.

## Counterparty / venue risk

Funds on an exchange are exposed to that exchange (outages, withdrawals halted, insolvency). Report the share of total
equity per venue; a venue holding most of the capital is a concentration to name, not a technical fault.

## Flags (each with its evidence)

| Flag | Condition | Level |
|---|---|---|
| Unexpected open position | open order with no running strategy that owns it, or a manual position | WARNING |
| Unmatched hedge leg | pair legs not equal and opposite after both fills | CRITICAL |
| Position older than its lifetime | Latency position open longer than `OrderLifeTime` + 60 s; strategy stopped with positions | CRITICAL when the strategy is stopped (positions unmanaged) |
| Drawdown growing fast | today's realised + unrealised loss beyond the equity manager's `maxLoss` share or the user's limit | CRITICAL |
| Excessive leverage | leverage the user confirmed above their own limit | WARNING |
| Insufficient margin / balance | "balance"/"funds" rejections, Hedge pair blocked for balance | CRITICAL |
| Repeated execution failures | rejection ratio > 5 %, `MaxErrors` reached, pair blocked | WARNING |
| Connectivity lost | `quoteStatus` / `tradeStatus` not CONNECTED for a session a running strategy uses | CRITICAL |
| Stale market data | `lastTick` old, `Max Delay` lines in the log | WARNING |
| Abnormal spread | spread p90 > 3 x median, or above the strategy's `MaxSpread*` most of the time | WARNING |
| Protection missing | live strategy with `MaxDelay` 0, no `MaxAccumulatedLots` / `VolumeLimit*`, equity control and equity manager both off | WARNING |

Alerts state: what, where (session / strategy / symbol), the evidence (values and times), the money at stake, the
suggested action and who must take it. No action is taken automatically (`safety-and-approval.md`).
