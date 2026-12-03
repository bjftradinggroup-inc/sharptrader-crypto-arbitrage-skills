# SharpTrader MCP: what each tool gives a crypto analysis, and what it cannot

Exact names and arguments: `mcp-tool-signatures.md`. Your client may prefix them (`sharptrader__list_sessions`).

## Words SharpTrader uses

- **Session**: one connection to one venue: a quotes connection and a trading connection (they can be different
  types). A crypto exchange account is a session. A session's symbols are named as the exchange names them.
- **Strategy**: trades on sessions. `type` `OneLeg` = the **Latency** strategy (one fast feed session, one traded slow
  session). `type` `Hedge` = the **Hedge** strategy (two traded sessions, one leg each).
- **Instrument rows**: a strategy's per-symbol settings (`lstInstruments` for Latency, `PairsList` for Hedge).
- Times are SharpTrader's computer's **local time with its UTC offset**; convert to UTC for any calculation that
  spans sources (`get_overview` gives the time zone).

## Tool groups

| Group | Tools | State |
|---|---|---|
| Read | `get_overview`, `list_sessions`, `list_strategies`, `get_strategy_settings`, `get_strategy_instruments`, `get_performance`, `get_orders`, `get_order_history`, `list_indicators`, `get_indicator_values`, `get_strategy_log`, `get_session_log`, `get_journal`, `get_news` | always on while the server runs |
| Control | `start_strategy`, `stop_strategy`, `start_all_strategies`, `stop_all_strategies`, `set_strategy_trading`, `connect_session`, `disconnect_session`, `connect_all_sessions`, `disconnect_all_sessions` | off until the user ticks it |
| Settings | `update_strategy_settings`, `update_strategy_instruments`, `create_strategy`, `clone_strategy`, `refresh_news`, `update_news_settings`, `update_news_events` | off until the user ticks it |
| Positions | `close_strategy_positions` | off until the user ticks it |

These skills work with the **Read** group. A change uses Settings or Control tools **only** after the user approved
that exact change (`safety-and-approval.md`). No tool here places an order; never look for a way to.

## What the Read tools return that matters here

| Tool | Fields to use |
|---|---|
| `get_overview` | `version`, `localTime`, `timeZone`, `allowed` (which groups are on), short status of sessions and strategies |
| `list_sessions` | `name`, `quoteConnection` and `tradeConnection` (connection types, below), `quoteStatus` / `tradeStatus` (CONNECTED, DISCONNECTED, CONNECTING, BROKEN, NONE), `ping` (text), `lastTick`, `accountCurrency`, `openOrders`, `avgExecutionMsOpen` / `avgExecutionMsClose`, `avgSlippageOpen` / `avgSlippageClose`, `initialEquity`, and `equity` / `balance` / `gain` only while the trading connection is connected |
| `list_strategies` | `id`, `label`, `type`, `status`, `tradingEnabled`, `sessions` (text), `allConnected`, `errors`, `openOrders`, `pnl`, `equityManager` |
| `get_strategy_settings` | every general setting with `type`, `value`, `values` (choices), `writable` (always / stopped / no), `optimization` (backtester's default sweep range, not a limit); `instrumentLists` |
| `get_strategy_instruments` | per list: field descriptions once, then every row's values; `live: true` adds the row's `Curr…` values (current differences, spreads, prices). Filter with `instrument` (index, symbol or label) and `collection` |
| `get_orders` | `state` open / closed (this run) / rejected / pending (sent, not answered yet); each order: `session`, `strategy` (label), `ticket`, `clientOrderId`, `positionId`, `symbol`, `side`, `type`, `status`, `volume`, `filledVolume`, `openTime`, `openPrice` (fill), `requestedPrice`, `profit`, `commission`, `swap`, `comment`, `executionMsOpen`, `slippageOpen`, `virtual`, optional `limitPrice`, `stopLoss`, `takeProfit`, `hiddenStopLoss`, `hiddenTakeProfit`, and for closed ones `closeTime`, `closePrice`, `executionMsClose`, `slippageClose` |
| `get_order_history` | the same order fields for closed orders saved in the database (`from`, `to`, up to 5000 per call; newest close first) |
| `get_performance` | `trades`, `wins`, `losses`, `winRatePercent`, `netProfit`, `grossProfit`, `grossLoss`, `commission`, `profitFactor`, `averageWin`, `averageLoss`, `largestWin`, `largestLoss`, `maxDrawdown` (closed-trade equity curve), `totalVolume`, `buy` / `sell`, `avgExecutionMsOpen/Close`, `avgSlippageOpen/Close`, `firstClose`, `lastClose`, `bySymbol` (top 50); filter by `strategy`, `session`, `period` (today, last3days, week, month, all) or `from` / `to` |
| `get_strategy_log` / `get_session_log` | log lines newest first, `contains` filter; `from`/`to` adds lines archived in the database. `connection`: `quotes` or `trading` |
| `get_journal` | program events and errors |
| `get_indicator_values` | an indicator on the candles SharpTrader collects for a session's symbol (M1 … MN), newest first, with warnings when collection is off or candles are missing |
| `get_news` | the News tab's economic calendar and which strategies use the news filter |

### Order fields: conventions

- `slippageOpen` / `slippageClose`: whole points of the symbol, **positive = against the trade** (a buy filled
  higher or a sell filled lower than requested), negative = better than requested.
- `executionMsOpen` / `executionMsClose`: milliseconds from sending to SharpTrader receiving the fill, measured on
  SharpTrader's clock. It includes the network both ways and the exchange's matching. It is not exchange-side time.
- `profit`: in the account currency as SharpTrader calculates it. **Net = `profit` + `commission`**, as SharpTrader's
  own statistics compute it.
- `commission`: for crypto it is often **not the exchange's fee**. Latency orders carry SharpTrader's estimate from
  the instrument's `Comission` setting (0 when that is 0). Hedge orders carry a commission only where the connector
  reports one (MEXC and Poloniex futures do; most others do not). Treat 0 as "not recorded", never as "free"
  (`performance-calculations.md`).
- `swap`: funding is generally not recorded for crypto positions: 0 = unknown, not zero cost.
- `virtual: true`: an emulated order (emulator mode or a virtual leg). Never mix virtual and real orders in one statistic.

## Connection types (`list_sessions`)

| Value | quotes connection means | trading connection means |
|---|---|---|
| `CRYPTO_WS` | WebSocket market data (push) | - |
| `CRYPTO_REST` | REST market data (polling at an interval) | REST orders; order states polled |
| `CRYPTO_WEBSOCKET` | - | WebSocket order entry |
| `FIX` | FIX market data | FIX orders |
| `BJF_FEED` | BJF fast feed (reference prices for the Latency strategy, never traded) | - |
| others (`IBAPI`, `RITHMIC`, `ITCH`, `CLICKER`) | not crypto | |

The exchange itself is not a field. Take it from the session name, look for it in the session log
(`get_session_log`, both connections: connection messages may name the exchange or its endpoint), and ask the user to
confirm it. Never guess an exchange from a symbol name alone.

## Probing whether a session has a symbol

There is no tool that lists a session's symbols or their contract details. To check that a symbol exists in a session,
call `get_indicator_values` (any indicator, e.g. `SMA`, `timeframe` `M1`, `count` 1). An error "Session 'X' has no symbol
'Y'" means it does not; values or a warning about candles mean it does. It reads a copy of the candles, changes nothing.

## Not available through MCP (mark UNKNOWN or ask)

| Needed for | Status | Where to get it |
|---|---|---|
| Exchange account type / VIP tier, API key permissions, rate limits | not exposed | the user, or the exchange's account page |
| Trading fee rates (maker/taker), funding rates and payments | not exposed (see `commission`, `swap` above) | the user's fee tier; the exchange's public fee and funding pages |
| Contract specifications: contract size, tick size, min quantity, quantity step, min notional, max order size, inverse/linear, settlement coin | not exposed | the exchange's public instrument endpoint or documentation (`contract-specs.md`) |
| Order book depth, 24 h volume, trade prints | not exposed (only top-of-book and the strategies' VWAP prices) | the exchange's public market data endpoints, when you can fetch them (`data-rules.md`) |
| Margin, margin ratio, leverage in use, liquidation price | not exposed (only equity / balance) | the exchange account; the user |
| Exchange-side timestamps | not exposed | - (all latency figures are SharpTrader-side) |
| Backtests and optimisation runs | not available over MCP | the user runs them in SharpTrader; you specify the test |
| Session properties (endpoints, credentials, symbols list, polling interval) | not exposed and not changeable | the user, in the session's properties window |
| Adding / removing instruments or pairs, assigning sessions, editing Mapping | not changeable over MCP | the user, in the strategy window |
| Scheduling | none in SharpTrader's MCP | `monitoring-plan.md` |
