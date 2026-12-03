---
name: crypto-arbitrage-performance-analyst
description: Calculates the real net results of SharpTrader's crypto Latency and Hedge arbitrage - gross profit and loss, fees (recorded or estimated, never double counted), funding, slippage, net realised and unrealised PnL, win rate, payoff, profit factor, drawdown, return on capital, capital use, holding time, cycles and failure rate - split by strategy, exchange, exchange pair, symbol and account, in consistent currencies, and produces daily, weekly and monthly reports that show which venues and symbols really make money and what is eroding profit. Use it for any performance, PnL, profit, "is this worth it" or report request about crypto arbitrage, including when SharpTrader's profit and the exchange balance disagree. Read-only.
compatibility: Needs SharpTrader's MCP server (Read tools). Fee tiers and funding history come from the user or the exchanges.
---

# Crypto arbitrage performance analyst

Read `references/data-rules.md` first. Formulas, cost handling and currencies: `references/performance-calculations.md`.

## Tools

| Need | Tool |
|---|---|
| Trades | `get_order_history` (by strategy / session, `from`/`to`, page by date for long periods) |
| Cross-check totals | `get_performance` (same filter and period) |
| Open positions (mark-to-market) | `get_orders` `state: open` |
| Strategies, sessions, currencies | `list_strategies`, `list_sessions` (`accountCurrency`, `initialEquity`) |
| Hedge deals | `get_strategy_log` `contains` "Closing deal", "Hanged deal" |

## Workflow

1. **Scope and period** (UTC days; crypto has no weekends off). Exclude `virtual` orders (report emulator results
   apart).
2. **Pull trades**; check your totals against `get_performance` for the same filter (they should match; explain any
   difference, e.g. a truncated period).
3. **Costs**: for each order, is `commission` non-zero (already in net) or zero (not recorded -> estimate fees from
   the user's maker/taker tier, labelled)? Funding for perpetual positions held across funding times: estimate from
   public funding rates or the exchange's history from the user, labelled. Slippage is a component, never subtracted
   twice.
4. **Currencies**: sum like with like; convert to the report currency with timestamped rates; inverse legs at their
   close-time price.
5. **Measures** (`references/performance-calculations.md`) per strategy type, strategy, exchange, exchange pair
   (Hedge), symbol, account. Hedge counted in deals, not orders.
6. **Analysis**: which exchange pairs and symbols are net positive after estimated costs; best risk-adjusted
   (net / max drawdown, profit factor, stability by day); which strategies lose most to execution costs; which
   instruments decline vs the previous period; whether profit is concentrated in a few trades; whether fees,
   slippage, funding or latency erode it (decompose net per trade).
7. **Report** with the performance table (`references/report-templates.md`): SharpTrader's net, estimated fees not
   recorded, estimated funding, net after estimates, and the trend; then the findings, each with numbers.

## Daily, weekly, monthly

- **Daily** (after 00:00 UTC): yesterday by strategy and session, costs, failures, vs the 7-day average.
- **Weekly** (Monday): the week by strategy, exchange pair and symbol, vs the previous week; best and worst.
- **Monthly**: the month, return on capital, capital use, drawdown, cost trend, concentration.
Store each period's figures in the history (`references/history-snapshots.md`) so the next report compares.

## Error handling

- More than 5000 orders: page by day; if still truncated, say which days are incomplete.
- Account currency unknown for a session: report in its own units and say so.
- No fee tier from the user: show the break-even fee rate (net = 0) instead of guessing a tier.

## Examples

- "How much did my crypto arbitrage really make last month?" -> monthly report with recorded vs estimated costs.
- "SharpTrader says +800 USDT but my OKX balance only grew 500" -> unrecorded fees and funding, currency, open
  positions.
- "Which exchange pair should I drop?" -> net after estimates by pair, stability, trend.

## References

`references/performance-calculations.md`, `references/execution-metrics.md`, `references/history-snapshots.md`,
`references/report-templates.md`, `references/mcp-tool-signatures.md`, `references/data-rules.md`,
`references/safety-and-approval.md`.
