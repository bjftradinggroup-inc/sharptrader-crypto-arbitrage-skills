# Latency strategy (type `OneLeg`) on crypto: analysis and optimisation

Settings: `settings-latency.md`. The strategy buys or sells on the **slow** venue when the **fast** feed shows a
price the slow venue has not reached yet, and exits on its hidden S/L, T/P, trailing, lifetime or reverse factor.

## What the logs give per trade

`get_strategy_log` (newest first, `contains` to filter, `from`/`to` for archived lines):

| Line (text to search) | Gives |
|---|---|
| `difference` - "[Tick n] Buy difference 0.214(0.150) percent detected on … Spread Fast/Slow … Bid Fast/Slow … Ask Fast/Slow … Offset Bid/Ask" | signal size vs `DiffToOpen`, both venues' prices and spreads at the signal |
| `was opened. <<Execution time:` | open fill, execution ms, slippage (points) |
| `was closed at price` / `closed on opposite signal` / `Reason: Reverse signal` | exit and its reason |
| `Exit values for` | entry diff, excess and slippage used by exit-by-entry-quality (licence option) |
| `Max Delay`, `Trading disabled`, `blocked`, `ERROR` | gates and circuit breakers that fired |

`get_order_history` gives the same trades with prices, profit, `executionMsOpen/Close`, `slippageOpen/Close`.
`get_strategy_instruments` with `live: true`, sampled, shows the current gap (`CurrBuyDiff`, `CurrSellDiff`) and
spreads.

## Economics of one trade (state it in the row's DiffUnits)

```
signal edge      = entry difference at the signal (log), e.g. 0.21 %
costs            = 2 x taker fee  +  open slippage  +  close slippage  (+ slow spread when CalcMethod is Standard and
                   IncludeSpreadInDiffCalc is off / Percent units: the entry price is the slow ask or bid)
captured         = realised move from fill to exit (order history: open and close prices)
net per trade    = captured - fees  (in money: profit + commission, with fees estimated when commission is 0 -
                   performance-calculations.md)
```
- **Break-even threshold**: `DiffToOpen` must exceed the expected costs with a margin. In Percent units with taker
  fees f % per side: `DiffToOpen > 2f + mean adverse slippage % (open + close)`. Example: 0.05 % taker per side, 0.03 %
  average adverse slippage per fill -> DiffToOpen above 0.16 % before any profit.
- **Capture ratio** = mean captured move / mean signal edge. Below ~0.5 the slow venue usually moves before the fill
  (late signal or slow execution); near 1 the gap is real and executable.
- **Adverse selection**: slippage that grows with the signal size means the order reaches the venue after it has
  moved. Group trades by entry difference: if the biggest signals lose most, the gap is gone by the time the order
  arrives.

## Separating data latency from execution latency

| Question | Evidence |
|---|---|
| Is the fast feed fast? | fast session's `quoteConnection` (`CRYPTO_WS` push vs `CRYPTO_REST` polling); session log reconnects; ticks fresh in sampled live values |
| Is the slow feed stale? | `Max Delay` blocks in the strategy log; slow quotes not changing between samples while the fast ones move |
| Is execution slow? | `executionMsOpen` distribution per session (`execution-metrics.md`); `tradeConnection` REST vs WebSocket |
| Does the gap outlive execution? | capture ratio by `executionMsOpen` bucket (< 50, 50-150, 150-500, > 500 ms): if trades above a bucket lose, gaps last less than that |

Only the last question tells whether opportunities are executable. If trades slower than X ms lose on average and
faster ones win, either execution must get faster (transport, location) or signals that need < X ms must be filtered
(larger `DiffToOpen`, `MinMove` impulse entries, `MaxSpreadSlow`).

## Recommendation patterns (each needs the measurement next to it)

| Measured | Candidate change (smallest first) | Watch out |
|---|---|---|
| Many signals, net negative, capture ratio low | raise `DiffToOpen` one step (optimisation step shown by SharpTrader) | fewer trades; check net per day, not per trade |
| Net negative and costs > edge on paper | raise `DiffToOpen` above break-even; set `Comission` so displayed profit is net | |
| Adverse slippage high and grows with size | lower `Lots`; `usedPrice` `VWAP_VOLUME`; `OpenWithLimitOrders` with `IOC` | limit IOC: lower fill ratio - measure it |
| Slippage spikes when the slow spread widens | set `MaxSpreadSlow` near the spread's p90 | blocks entries at thin moments (intended) |
| Losses right after reconnects, `ERROR` bursts | `DisableTradingAfterDisconnect` on; `MaxDelay` from measured tick gaps; `DiffLimit` against bad prints | |
| Stale slow quotes (`Max Delay` blocks often) | slow quotes over WebSocket if the venue has it (`exchange-connectors.md`) | a change of session type is done by the user in SharpTrader |
| Gaps shorter than execution time | `MinMove` impulse entry (30-50 ms `TrendIntervalMs`, Min move above the slow spread), or larger `DiffToOpen` | test on an emulator clone first |
| Persistent one-sided gap (basis) | offsets: `OffsetCalc` on, or `SlowBidOffset`/`SlowAskOffset` from the measured basis | a basis is not latency; without offsets the strategy trades it |
| Exits give back profit | `MinProfit` / `TrailingStep` in Percent; `ReverseFactor` | each changes the exit; one at a time |
| Exposure grows during bursts | `MaxAccumulatedLots`, `TradePause` | |
| Exits poor after bad fills | exit values by entry quality (`DiffExcessFactor`, `SlippageFactor`, `CriticalSlippage`, licence option) | |

Never: lower `DiffToOpen` because "more signals = more profit" without cost evidence; switch `ReverseTrading`; turn on
`randomClose` (it disables the hidden stop loss and trailing); set `MaxSpreadSlow` / `MaxSpreadFast` to 0; set
`DiffLimit` negative.

## Exchange rules

- Respect each exchange's API terms and rate limits. Do not recommend anything meant to evade an exchange's controls,
  rate limiting or surveillance, or to exploit a malfunction of a venue.
- A venue that shows wrong or frozen prices is a data fault, not an opportunity: recommend `DiffLimit` and
  `MaxDelay` protection, not trading it.
