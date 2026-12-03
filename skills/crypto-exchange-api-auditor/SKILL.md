---
name: crypto-exchange-api-auditor
description: Audits how SharpTrader connects to each crypto exchange - REST polling vs WebSocket market data, REST vs WebSocket vs FIX order entry, connection status, quote freshness, execution latency, reconnects, throttling and rejections - and says which connection type SharpTrader supports for that exchange and whether switching would measurably help. Use it when the user asks whether their exchange connections are set up well, whether to use WebSocket instead of REST, why quotes look stale or orders are slow, how often a session reconnects, or for an exchange connectivity audit, even if they only name one exchange or say "my Binance session is slow". Read-only.
compatibility: Needs SharpTrader's MCP server (Read tools). Public exchange documentation helps when the agent can fetch web pages.
---

# Exchange connection and API auditor

Find out, per crypto session, which transport SharpTrader uses for quotes and for orders, how well it performs, and
whether a better supported option exists. Read `references/data-rules.md` and `references/safety-and-approval.md`
first: this skill never changes a connection (SharpTrader's MCP cannot change session properties anyway; the user
does it in the session's properties window).

## Tools

| Step | Tool | What you take |
|---|---|---|
| Inventory | `get_overview`, `list_sessions` | session names, `quoteConnection`, `tradeConnection`, statuses, `ping`, `lastTick`, `avgExecutionMs*`, `avgSlippage*` |
| Who uses it | `list_strategies` | which strategies run on each session (`sessions` text, `type`) |
| Exchange identity | `get_session_log` (quotes, trading) | connection messages; then confirm with the user |
| Health over time | `get_session_log` with `contains` "disconnect", "reconnect", "error", "429", "limit", "timeout"; `from` for older days | reconnects/day, throttling text |
| Execution | `get_order_history` per session (last 7 days), `get_orders` `rejected` | `executionMsOpen/Close` distributions, rejection count and reasons |
| Freshness | `get_strategy_instruments` `live: true` sampled 5+ times about 2 s apart for a symbol on the session | do the slow quotes change while the fast ones move? |
| Stale gates | `get_strategy_log` `contains` "Max Delay" | how often entries were blocked by stale quotes |

Exact arguments: `references/mcp-tool-signatures.md`. Field meanings: `references/mcp-tools.md`.

## Workflow

1. **Inventory** every session whose connection type is `CRYPTO_REST`, `CRYPTO_WS`, `CRYPTO_WEBSOCKET`, `FIX` or
   `BJF_FEED` (the last is a fast feed, never traded). Note the strategies using each one.
2. **Identify the exchange and market** (spot / USDT-M perpetual / coin-M / futures) from the name and the log;
   ask the user to confirm. Ask for what MCP cannot show: account type (individual, VIP tier, institutional, market
   maker), API key permissions (trading on, withdrawals off, IP whitelist), and any rate-limit warnings the exchange
   has sent. Missing answers stay UNKNOWN.
3. **Look up what SharpTrader offers** for that exchange in `references/exchange-connectors.md` (REST, WS quotes,
   WS orders). For any non-SharpTrader claim (FIX availability, institutional endpoints, current rate limits), cite the
   exchange's official API documentation with its date, or mark it UNKNOWN.
4. **Measure** (`references/execution-metrics.md`): execution time p50/p95/max per session and order type, rejection
   ratio and reasons, reconnects per day, `ping`, quote freshness from the samples and `Max Delay` lines. Keep market
   data health and order execution health in separate columns.
5. **Judge each session**:
   - quotes over `CRYPTO_REST` polling **and** a `WS quotes` entry exists **and** measurements show stale or slow
     quotes (Max Delay blocks, slow quotes that lag the fast feed, signals that vanish before fills) -> recommend
     WebSocket quotes, with the evidence;
   - quotes over `CRYPTO_REST` but no WS entry -> no SharpTrader alternative; say so;
   - orders over `CRYPTO_REST` with a `WS orders` entry -> a candidate, not a certainty: recommend a measured trial
     (compare `executionMsOpen` p50/p95 before and after on the same symbols and hours). Never state WebSocket order
     entry is faster in general;
   - FIX -> only where the user's account has it and the exchange documents it; status UNKNOWN until tried;
   - reconnect storms, 429 / rate-limit text, rejection bursts -> name them with times; suggest fewer polled symbols
     on that session or a WebSocket connection, and `DisableTradingAfterDisconnect` on the strategies using it;
   - a session on an exchange that no longer operates -> CRITICAL.
6. **Report** with the Exchange connectivity audit table (`references/report-templates.md`), one row per session:

   | Exchange | Current API | Available APIs | Measured Latency | Feed Quality | Recommendation |
   |---|---|---|---|---|---|

   followed by the detailed table, the evidence, the open questions, and "No connection was changed".

## Error handling

- A session's `tradeStatus` / `quoteStatus` is not CONNECTED: report it first; skip latency figures for it (UNKNOWN).
- `get_order_history` empty for a session: execution UNKNOWN; say how many days you looked at.
- Archived log not readable (the result has a `note`): use the lines in memory and say the period they cover.
- Read tools refused: SharpTrader's MCP server is off or the token is wrong - ask the user to check Settings -> AI
  agents (MCP).

## Examples

- "Is my MEXC futures session set up right?" -> inventory, `WS_MEXC_FUTURES` quotes + `MEXC_FUTURES` REST orders is
  the only SharpTrader combination for orders there; measure; report.
- "Quotes on my Kraken session look stale" -> freshness samples, Max Delay lines, `CRYPTO_REST` vs `WS_KRAKEN`.
- "Should I switch everything to WebSocket?" -> per session, only where SharpTrader supports it and the data shows a
  problem; order transport judged separately with a trial.

## References

`references/mcp-tools.md`, `references/mcp-tool-signatures.md`, `references/exchange-connectors.md`,
`references/execution-metrics.md`, `references/report-templates.md`, `references/data-rules.md`,
`references/safety-and-approval.md`.
