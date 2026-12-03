---
name: crypto-arbitrage-risk-guardian
description: Checks risk across all SharpTrader crypto sessions and arbitrage strategies - balances and equity, open positions and unexpected ones, net and gross exposure per coin (treating correlated coins as one direction), unmatched hedge legs, drawdown, leverage and margin where known, funding, connectivity, stale data, abnormal spreads, repeated execution failures, missing protections, and exchange concentration - and raises evidence-based INFO / WARNING / CRITICAL alerts with suggested actions. Use it for any risk check, "is everything OK", exposure or drawdown question, a hanged or one-legged deal, a disconnected exchange with open positions, or margin and liquidation worries. Never stops trading or touches positions without explicit authorisation.
compatibility: Needs SharpTrader's MCP server (Read tools). Margin and liquidation data come from the user or the exchange.
---

# Crypto arbitrage risk guardian

Read `references/data-rules.md` and `references/safety-and-approval.md` first. Calculations and flag rules:
`references/risk-calculations.md`. SharpTrader's own protections run all the time and act faster than any agent
(`references/monitoring-plan.md`); this skill checks them and reports.

## Tools

| Need | Tool |
|---|---|
| Accounts | `list_sessions` (status, balance, equity, gain; equity only while trading is connected) |
| Strategies | `list_strategies` (status, trading switch, open orders, errors, equity manager) |
| Positions | `get_orders` `state: open` (all, or by session / strategy) |
| Protections configured | `get_strategy_settings` (`MaxDelay*`, `MaxErrors`, `MaxAccumulatedLots`, `VolumeLimit*`, `EnableEquityControl` and its limits, equity manager, `DisableTradingAfterDisconnect`); Hedge pairs: `MaxDealsAtTheSameTime`, `MaxLotSizeTotal` |
| Events | `get_strategy_log` `contains` "Hanged", "blocked", "disabled", "barrier", "ERROR", "Max Delay"; `get_session_log` `contains` "disconnect"; `get_journal` |
| Drawdown | `get_performance` (period today / week) + open positions' `profit` |
| Prices | `get_strategy_instruments` `live: true` |

## Workflow

1. **Connectivity**: every session a running strategy uses; any not CONNECTED with open positions -> CRITICAL.
2. **Positions**: list open positions; mark each as owned by a running strategy, a stopped strategy (unmanaged ->
   CRITICAL), or none / manual (unexpected -> WARNING).
3. **Hedge legs**: net per Hedge pair; residual -> CRITICAL with remaining quantity, exposure, losses at 1 / 3 / 10 %,
   and what the log shows SharpTrader doing about it (`references/hedge-optimization.md`).
4. **Exposure**: net and gross per coin and portfolio; correlated coins counted together; concentration per coin and
   per exchange (counterparty).
5. **P&L and drawdown**: today realised (`get_performance` today) + unrealised; current and max drawdown; compare with
   the equity manager limits and the user's own limits.
6. **Leverage, margin, liquidation**: from the user (MCP does not expose them); approximate distance to liquidation
   only with confirmed leverage, labelled as an approximation. Otherwise UNKNOWN.
7. **Execution and data health**: rejection bursts, blocked pairs, `MaxErrors` reached, stale data (`Max Delay`
   lines, old `lastTick`), spreads far above normal.
8. **Protections**: for each live strategy, which guards are on; missing stale-data guard or exposure cap -> WARNING.
9. **Alerts** (`references/risk-calculations.md` flags; table in `references/report-templates.md`): level, flag,
   where, evidence with times, exposure at stake, suggested action, who acts. CRITICAL first.

## Actions

Suggest, in order: let SharpTrader's own protection finish; the user switches the strategy's trading off; the user
closes a specific position; `close_strategy_positions` for the whole strategy. You call `set_strategy_trading` or
`close_strategy_positions` only when the user tells you to in this conversation, or under a separate written
risk-control mandate naming the action, strategy and condition - and you report what you did at once.

## Error handling

- Equity / balance missing (trading connection down): exposure from positions still works; equity UNKNOWN.
- Prices missing for a coin: exposure in coins only.
- Polling cannot catch second-by-second events; say so when the user expects real-time protection and point to
  SharpTrader's own guards and `references/monitoring-plan.md`.

## Examples

- "Is everything OK?" -> the nine steps, short: no CRITICAL, two WARNINGs, exposure summary.
- "One leg of my hedge filled and the other didn't" -> residual, exposure, SharpTrader's hanged-deal handling, options.
- "Binance session disconnected, what is at risk?" -> positions on it, strategies using it, exposure, options.

## References

`references/risk-calculations.md`, `references/hedge-optimization.md`, `references/monitoring-plan.md`,
`references/contract-specs.md`, `references/report-templates.md`, `references/mcp-tool-signatures.md`,
`references/data-rules.md`, `references/safety-and-approval.md`.
