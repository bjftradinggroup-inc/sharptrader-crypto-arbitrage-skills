# Execution quality metrics

## Where the numbers come from

All from SharpTrader's own clock (local time with UTC offset); there are no exchange-side timestamps over MCP. Never
mix these with exchange-reported times in one statistic.

| Metric | Source field | Meaning |
|---|---|---|
| Open execution time | `executionMsOpen` (order) | ms from sending the opening order to receiving its fill |
| Close execution time | `executionMsClose` | same for the close |
| Open / close slippage | `slippageOpen`, `slippageClose` | whole points vs the requested price; **positive = adverse** |
| Requested vs fill | `requestedPrice`, `openPrice`, `closePrice` | slippage in price and bps |
| Partial fills | `filledVolume` < `volume` | |
| Rejections | `get_orders` state `rejected`; strategy log lines with "rejected"; Hedge "blocked" lines | |
| Pending too long | `get_orders` state `pending` older than a few seconds | lost answers, slow REST polling |
| Session averages | `list_sessions` `avgExecutionMsOpen/Close`, `avgSlippageOpen/Close` | SharpTrader's running averages |
| Connection health | `ping`, `lastTick`, `get_session_log` (quotes and trading) | reconnects, errors, throttling text |
| Data latency proxy | Latency live values sampled over time; `MaxDelay` blocks in the strategy log | stale quotes |

## Statistics to report

Per exchange (session), strategy, symbol, order type (`type`: MARKET / LIMIT) and hour of day (UTC):

```
count, mean, median (p50), p95, p99, max           of executionMsOpen and executionMsClose
mean adverse slippage   = mean(max(slippage, 0))    worst = max(slippage)
favourable share        = share of slippage < 0
fill ratio              = filled / sent             (sent = filled + rejected + cancelled; use the log for cancels)
partial fill ratio      = filled with filledVolume < volume / filled
rejection ratio         = rejected / sent
net execution cost (bps)= (adverse slippage in price + fee) / price x 10 000, averaged per fill
```
Percentiles: sort the values, p = value at rank ceil(p/100 x n). With fewer than 30 orders show the values, not
percentiles, and say the sample is small.

## Converting points to money

```
slippage_price = slippage_points x 10^-Digits
slippage_quote = slippage_price x coins            (coins: contract-specs.md)
```
Use the symbol's real precision; if Digits is UNKNOWN, report points only.

## Deterioration

Compare a recent window with a baseline window of the same length and hours (crypto has strong hour-of-day effects):

| Signal | Threshold for a WARNING (CRITICAL at 2x) |
|---|---|
| p95 execution time | +50 % vs baseline |
| mean adverse slippage | +50 % and at least 1 point |
| fill ratio | -10 percentage points |
| rejection ratio | above 5 % |
| reconnects in the session log | more than 3 per day |

Then show the money effect: `delta_cost = (recent cost per trade - baseline cost per trade) x trades per day`.

## Telling causes apart

| Pattern | Likely cause | Check |
|---|---|---|
| Long `executionMsOpen` / `executionMsClose` on every order of a session, also small ones | network path or REST polling of order states | `ping`, session log, `tradeConnection` type |
| Long times only at busy hours | exchange matching / rate limits | session log for 429 / "too many requests" text |
| Adverse slippage grows with order size | thin book | `liquidity-calculations.md` |
| Adverse slippage on fast moves only | signal arrives late (adverse selection) | Latency: entry diff vs slippage, `latency-optimization.md` |
| Rejections with "balance" / "funds" | inventory or margin | balances, Hedge block lines |
| Rejections right after a reconnect | stale prices or session not ready | `DisableTradingAfterDisconnect`, `MaxDelay` |

A pattern is a hypothesis until the data separates it from the others; say which data would.
