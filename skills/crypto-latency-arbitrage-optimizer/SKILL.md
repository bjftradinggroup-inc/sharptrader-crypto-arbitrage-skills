---
name: crypto-latency-arbitrage-optimizer
description: Analyses and improves SharpTrader Latency arbitrage strategies (type OneLeg - a fast reference feed against a slower crypto exchange that is traded) using their real settings, logs and fills - signal frequency and size, how much of each gap is captured after execution delay, fees, spread and slippage, adverse selection, stale data, reconnect losses - and proposes small, evidence-based setting changes for the user to approve. Use it when the user asks why a latency strategy loses or trades too little or too much, how to set Diff to open, Min move, spreads, offsets, trailing or limit orders for crypto, whether gaps are executable, or to optimise or review a OneLeg strategy. Never changes settings without explicit approval.
compatibility: Needs SharpTrader's MCP server (Read tools; applying an approved change also needs the Settings group).
---

# Crypto Latency arbitrage optimizer

Read `references/data-rules.md` and `references/safety-and-approval.md` first. Settings (names, types, change rules,
defaults, what each does): `references/settings-latency.md`; method: `references/latency-optimization.md`.

## Tools

| Need | Tool |
|---|---|
| The strategy | `list_strategies` (type `OneLeg`), `get_strategy_settings`, `get_strategy_instruments` (`lstInstruments`) |
| Sessions behind it | `list_sessions` (fast = `FastSessionName`, slow = `SlowSessionName`) |
| Signals and outcomes | `get_strategy_log` `contains` "difference", "was opened", "was closed", "Reverse signal", "Max Delay", "disabled", "ERROR"; `from` for older days |
| Trades | `get_order_history` (strategy), `get_performance` (strategy, period) |
| Current gaps and spreads | `get_strategy_instruments` `live: true`, sampled |
| Volatility | `get_indicator_values` on the slow session |
| Apply an approved change | `update_strategy_instruments` (row values, any time) / `update_strategy_settings` (general, strategy stopped) |

## Workflow

1. **Snapshot** the full settings (general + every row) and keep it (`references/history-snapshots.md`).
2. **Understand the setup** per row: fast and slow symbols (resolution in `references/symbol-normalization.md`),
   `DiffUnits` (Percent is usual for crypto), `CalcMethod`, `usedPrice`, entry mode (`DiffToOpen` alone or `MinMove`
   impulse), exits (`StopLoss`, `TakeProfit`, `MinProfit`, `TrailingStep`, `OrderLifeTime`, `ReverseFactor`), gates
   (`MaxSpreadSlow/Fast`, `MaxDelay`, `DiffLimit`, `TradePause`), size and caps (`Lots`, `MaxAccumulatedLots`),
   order types (`OpenWithLimitOrders`, `LimitOrdersTypeOpen`). Flag NO EFFECT settings the user relies on, and risky
   states (`randomClose` on = hidden stops not managed; `StopLoss` 0 = no trailing; `MaxSpread*` 0; negative
   `DiffLimit`; `MaxDelay` 0).
3. **Rebuild trades** for the period (default last 7 days, UTC): signal line (difference, both venues' prices and
   spreads), open fill (execution ms, slippage), exit and reason, profit. Keep signals that did not lead to an order
   and the gate that stopped them.
4. **Measure** (`references/latency-optimization.md`, `references/execution-metrics.md`):
   - signals per hour, trades per hour, block reasons;
   - signal edge vs costs (taker fees from the user, spread, slippage) -> break-even `DiffToOpen`;
   - capture ratio overall and by `executionMsOpen` bucket and by entry-difference bucket (adverse selection);
   - exits: share by reason, give-back from peak where visible;
   - data latency (fast and slow feed health) separately from execution latency.
5. **Find the highest-impact issue** - one. Rank by money per day it costs, with the evidence.
6. **Propose** the smallest change that addresses it (table in `references/report-templates.md`: parameter,
   current, proposed, reason, expected impact, risk, confidence, change rule any time / stopped), with the rollback
   values, the success criterion and a test plan: an emulator clone first where the change is not trivially safe
   (`references/safety-and-approval.md`), or a backtest the user runs (give the period and out-of-sample split).
7. **Only on explicit approval** apply it exactly as approved, read it back, record it, and schedule the evaluation
   (after at least 30 trades or the agreed time).

## Rules

- Use executable prices and measured fills, never theoretical gaps alone.
- One change at a time per strategy; never several "while we are at it".
- Do not lower `DiffToOpen` for more trades without cost evidence; do not widen stops to "avoid losses" without the
  money effect; never recommend `ReverseTrading`, `randomClose`, or removing a protection.
- Respect exchange rules and rate limits; a venue showing wrong or frozen prices is a fault to guard against, not an
  opportunity.

## Error handling

- Too few trades (< 30): report what is seen, propose data collection (longer period, emulator clone) rather than
  tuning.
- Logs rolled out of memory: use `from`/`to` for archived lines; if archives are unreadable say which days are missing.
- Change refused (window open in SharpTrader, wrong value, strategy running for a `stopped` setting): nothing changed;
  report the tool's message and the next step for the user.

## Examples

- "My BTC latency strategy on Gate made 200 trades and lost money this week" -> costs vs edge, capture by execution
  time; likely `DiffToOpen` below break-even or slow REST orders; one proposal.
- "Should I use Min move?" -> gap lifetime vs execution time evidence; propose an emulator clone with `MinMove` set
  above the slow spread, `TrendIntervalMs` 30-50.
- "Slippage is killing me on ALT/USDT" -> slippage by size and spread; `MaxSpreadSlow`, `Lots`, `usedPrice`
  `VWAP_VOLUME`.

## References

`references/settings-latency.md`, `references/latency-optimization.md`, `references/execution-metrics.md`,
`references/liquidity-calculations.md`, `references/history-snapshots.md`, `references/report-templates.md`,
`references/mcp-tool-signatures.md`, `references/data-rules.md`, `references/safety-and-approval.md`.
