# Performance calculations

## Data

- `get_order_history` for trades (closed orders saved in the database a few seconds after closing; up to 5000 per
  call - page by `from`/`to` for longer periods). Filter by `strategy` or `session`.
- `get_performance` for SharpTrader's own statistics of the same orders (use it to cross-check your totals).
- Exclude `virtual: true` orders from real results; report emulator results separately.
- Times are local with offset: convert to UTC before bucketing days, weeks and months, and state the time zone of the
  report.

## Costs: never double count, never drop

| Cost | Recorded? | What to do |
|---|---|---|
| Trading fees | `commission` (net = profit + commission). Latency: SharpTrader's estimate from the instrument's `Comission` setting, 0 when unset. Hedge: only where the connector reports it (MEXC, Poloniex futures) | non-zero: already in net - do not add again. Zero: estimate `fee = notional x fee rate` per fill from the user's fee tier; show "net after estimated fees" separately from SharpTrader's net |
| Slippage | already inside the fill prices, so inside `profit` | report it as a component (`execution-metrics.md`), never subtract it again |
| Funding (perpetuals) | `swap` usually 0 = not recorded | estimate from the funding rates for positions held across funding times, labelled estimate; or ask the user for the exchange's funding history |
| Spread | inside fill prices | component only |

## Currency

- `profit` is in the session's `accountCurrency` (or the settlement currency the connector reports). Sum only like
  currencies. To report in USD: convert USDT/USDC/coin amounts at a rate with a timestamp and source; for coin-margined
  (inverse) legs convert each trade at its close time's price.
- Show realised (closed) and mark-to-market (open positions' `profit`) separately.

## Measures

```
gross profit   = sum of net > 0          gross loss = sum of net < 0
net realised   = gross profit + gross loss
win rate       = trades with net >= 0 / trades      (SharpTrader counts 0 as a win)
average win / average loss, payoff = average win / |average loss|
profit factor  = gross profit / |gross loss|
max drawdown   = largest peak-to-trough fall of cumulative net (close-time order)
return on capital = net / capital allocated (the user's figure, or the session's initial equity - say which)
capital utilisation = average gross exposure / capital
average holding time = mean(closeTime - openTime)
execution failure rate = rejected / sent        (execution-metrics.md)
concentration  = share of net from the best 5 % of trades; share from the best symbol
```
Hedge: a deal is two legs; count deals (`hedge-optimization.md`), not orders, for win rate and averages.

## Breakdowns

By strategy type (Latency, Hedge), strategy, session (exchange), exchange pair (Hedge: session 1 + session 2),
symbol, account, hour of day (UTC), day. For each: trades, net, net per trade, profit factor, costs per trade, and the
trend versus the previous period of the same length.

## Diagnosing a decline

Decompose net per trade = gross capture - fees - slippage - funding, for the recent and the previous period. The
component that moved most is the lead; then check execution (`execution-metrics.md`), liquidity, and settings changes
in the history (`history-snapshots.md`). With fewer than 30 trades in a period, say that a change may be noise.

## Report periods

Daily (UTC day), weekly (Monday-Sunday, UTC), monthly (calendar month, UTC). Crypto trades every day: no weekend
gaps; never drop Saturday and Sunday.
