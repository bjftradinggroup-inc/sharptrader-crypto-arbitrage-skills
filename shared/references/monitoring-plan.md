# Monitoring and automation

## What already runs inside SharpTrader, all the time

The first line of defence does not depend on any agent. Check that it is configured (`risk-calculations.md`):
stale-data guards (`MaxDelay`, `MaxDelay1/2`), error stops (`MaxErrors`, Hedge pair blocking), circuit breakers
(`checkMaxExecutionTime`, `checkMaxSlippage`, `MaxConsecutiveLoseOrders`, `DisableTradingAfterDisconnect`), exposure caps
(`MaxAccumulatedLots`, `VolumeLimit1/2`, `MaxDealsAtTheSameTime`, `MaxLotSizeTotal`), equity protection
(`EnableEquityControl`, the equity manager), Hedge's own closing of hanged deals, and each strategy's own exits. An
agent's polling is a second, slower layer: it reviews and alerts, it does not replace these.

## Proposed schedule (UTC internally, local time in reports)

| Task | Frequency | Tools (read-only) | Polling enough? |
|---|---|---|---|
| Exchange connectivity | 5 min | `list_sessions`, `get_session_log` (contains disconnect / error) | yes for review; SharpTrader's own reconnect and `DisableTradingAfterDisconnect` act faster |
| Unmatched hedge legs | 1 min | `get_orders` open, `get_strategy_log` contains "Hanged" / "blocked" | **no** - a leg can move a lot in a minute; SharpTrader's own hanged-deal handling is the real protection; polling only verifies it |
| Risk | 1 min | `list_sessions`, `get_orders` open, `list_strategies` | **no** for fast drawdowns - rely on equity control and the equity manager; polling reports |
| Execution quality | 5 min | `get_orders` closed / rejected, `list_sessions` averages | yes |
| Symbol mapping | daily and after any settings change | `get_strategy_settings`, `get_strategy_instruments`, probes | yes |
| Liquidity / volatility scan | hourly | `get_indicator_values`, live values, public data | yes |
| Settings audit | daily | `get_strategy_settings`, `get_strategy_instruments` + history | yes |
| Daily performance | daily, after 00:00 UTC | `get_order_history`, `get_performance` | yes |
| Weekly optimisation | Monday | history + results | yes |
| Monthly review | 1st of month | history + results | yes |

Crypto runs every day: no weekend pause.

## Who can run it

| Runner | Reaches SharpTrader's MCP? | Runs when no one is watching? |
|---|---|---|
| A chat (Claude Desktop, ChatGPT, …) | yes, while the chat is open | **no** - a closed chat monitors nothing |
| A loop inside an open Claude Code session on the SharpTrader computer (e.g. `/loop 5m …`) | yes (local address) | only while that session stays open |
| Cloud-scheduled agents (run on the AI provider's servers) | only if SharpTrader's MCP server is reachable from the internet with a trusted HTTPS certificate and the agent platform can be given the token - check before relying on it; most setups listen on 127.0.0.1 only | yes, on schedule |
| An independent service on the SharpTrader computer | yes (local address) | yes |

Before proposing a scheduled agent, test one scheduled run end to end (it reads `get_overview`) and show the user the
result. Never say a schedule "monitors" until such a run has succeeded.

## Independent monitor: implementation plan (not installed without approval)

A small C# Windows Service (or a Task Scheduler job) on the same VPS:

1. **Transport**: HTTP POST JSON-RPC to SharpTrader's MCP endpoint (`http://127.0.0.1:47350/mcp` by default; the
   address and token are on SharpTrader's AI agents (MCP) page), header `Authorization: Bearer <token>`, methods
   `initialize` then `tools/call`. Store the token with Windows DPAPI, never in plain text.
2. **Read tools only**: `list_sessions`, `list_strategies`, `get_orders` (open, rejected), `get_strategy_log`
   (contains "Hanged", "blocked", "ERROR", "Max Delay"). The service never calls Control, Settings or Positions tools.
3. **Rules**: the flags of `risk-calculations.md` with the user's thresholds in a JSON config.
4. **Alerts**: e-mail, Telegram or similar - the user chooses and provides credentials; rate-limit repeats (one alert
   per condition per 15 minutes) and send a "resolved" message.
5. **Health**: the service alerts when SharpTrader's MCP does not answer for 2 minutes (SharpTrader closed, server
   off, token changed).
6. **Logs**: one JSON line per check in a rolling file, also usable as history (`history-snapshots.md`).
7. **Install**: only after the user approves the plan, the code and the install steps; uninstall steps included.

Event-driven monitoring (reacting within a second to a hanged deal) is not possible over MCP polling; the only
sub-second protections are the ones inside SharpTrader.
