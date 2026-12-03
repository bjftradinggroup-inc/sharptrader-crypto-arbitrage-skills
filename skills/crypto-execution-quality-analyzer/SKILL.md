---
name: crypto-execution-quality-analyzer
description: Measures how well SharpTrader's orders execute on each crypto exchange - order latency (mean, median, p95, p99, worst), slippage (average and worst adverse), fill, partial-fill and rejection ratios, cancellations, timeouts, throttling, and the net execution cost against expectations - per exchange, account, strategy, symbol, order type and hour, detects deterioration against a baseline and shows what it costs in money. Use it when the user asks about slippage, fills, execution speed, rejected or stuck orders, whether an exchange got worse, or which venue executes best, or for an execution quality report. Read-only.
compatibility: Needs SharpTrader's MCP server (Read tools).
---

# Crypto execution quality analyzer

Read `references/data-rules.md` first. All latency figures are SharpTrader-side (send to fill on its computer);
never mix them with exchange timestamps. Definitions and thresholds: `references/execution-metrics.md`.

## Tools

| Need | Tool |
|---|---|
| Fills with times and slippage | `get_order_history` (by `session` or `strategy`, `from`/`to`, up to 5000 per call - page through longer periods) |
| Today's open / rejected / pending | `get_orders` `state` open, closed, rejected, pending |
| Session averages, connection | `list_sessions` (`avgExecutionMs*`, `avgSlippage*`, `ping`, connection types) |
| Rejection and throttling text | `get_session_log` (`trading`) `contains` "reject", "429", "limit", "timeout"; `get_strategy_log` `contains` "rejected", "cancel", "partially" |
| Prices for money conversion | `get_strategy_instruments` `live: true`; Digits from the row |

## Workflow

1. Define scope and two windows: **recent** (default last 24 h) and **baseline** (the 7 days before, same hours,
   UTC). Exclude `virtual` orders.
2. Pull fills; compute per group (exchange/session, account, strategy, symbol, order type, hour): count; mean,
   median, p95, p99, max of `executionMsOpen` and `executionMsClose`; adverse slippage mean and worst
   (positive = adverse), favourable share; fill, partial-fill and rejection ratios (sent = filled + rejected +
   cancelled from the logs); net execution cost in bps including fees (recorded or estimated, labelled).
3. Show how execution varies with conditions: by hour, by order size, by spread at the signal (from the strategy
   log), by `type` (MARKET vs LIMIT IOC/FOK).
4. **Deterioration**: compare recent vs baseline with the thresholds of `references/execution-metrics.md`; for each
   WARNING / CRITICAL give the money effect per day (`delta cost per trade x trades per day`) and the share of the
   strategy's net it represents.
5. **Likely causes**, as hypotheses with the evidence that would confirm each (network / REST polling / matching load
   / thin book / late signal / inventory) - see the cause table in `references/execution-metrics.md`. Hand over to
   `crypto-exchange-api-auditor` (transport), `crypto-liquidity-volatility-scanner` (depth), or the strategy
   optimizers (thresholds, order types) as fits.
6. **Report** with the Execution quality table (`references/report-templates.md`) and a short comparison of venues:
   which executes best for the same symbol and size, with sample sizes.

## Error handling

- Fewer than 30 fills in a group: list the values, no percentiles, "small sample".
- `executionMsOpen` / `executionMsClose` 0 or missing on some orders (emulated, reloaded after a restart): exclude them and say how many.
- Slippage in points but Digits unknown: report points only.

## Examples

- "Did execution on HTX get worse this week?" -> recent vs baseline per symbol, thresholds, money effect.
- "Which exchange fills my BTC orders best?" -> same symbol, comparable size and hours, per venue.
- "Why so many rejections on my Bitget session?" -> rejection texts from the logs, ratio over time, likely cause.

## References

`references/execution-metrics.md`, `references/mcp-tools.md`, `references/mcp-tool-signatures.md`,
`references/report-templates.md`, `references/data-rules.md`, `references/safety-and-approval.md`.
