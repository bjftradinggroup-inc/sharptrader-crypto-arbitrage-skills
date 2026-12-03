---
name: crypto-liquidity-volatility-scanner
description: Finds crypto instruments worth arbitraging on the user's own SharpTrader-connected exchanges - real executable liquidity at the intended order size, competitive and stable spreads, meaningful movement, reliable data - and ranks them with the measured figures, data timestamps and the reasons. Runs a liquidity safety test (depth, entry and exit slippage, spread cost, impact, maximum safe size, stressed liquidation) on each leg. Use it when the user asks which coins or pairs to trade, which symbols to add to a Latency or Hedge strategy, whether a symbol is liquid enough, how big orders can be, or for a market scan - even when they only say "find me better symbols". Read-only; never invents market data.
compatibility: Needs SharpTrader's MCP server (Read tools). Order book depth and traded volume need the exchanges' public market data (a web fetch tool) or figures from the user.
---

# Crypto liquidity and volatility scanner

Goal: liquid instruments with meaningful movement, tight spreads, enough depth and reliable execution - not the most
volatile coin. Read `references/data-rules.md` first: every figure has a source and a UTC time; what you cannot
measure is UNKNOWN.

## The universe

Only instruments the user can actually trade through SharpTrader:
1. `list_sessions` -> crypto sessions that are CONNECTED; confirm the exchange and market with the user
   (`references/exchange-connectors.md`).
2. Candidates: symbols already in the user's Latency / Hedge strategies (`get_strategy_instruments`), symbols the user
   names, and - if the user wants new ones - the exchange's listed instruments from its public instrument endpoint.
3. Each candidate must exist in the session: probe with `get_indicator_values` (`references/symbol-normalization.md`).
   For a Hedge candidate, on **both** sessions.

## Measures and where they come from

| Measure | SharpTrader (MCP) | Public exchange data |
|---|---|---|
| Spread median / p90, stability | `get_strategy_instruments` `live: true` sampled 20+ times (only for symbols in a strategy) | ticker / top of book sampled |
| ATR %, realised volatility, range, spikes, gaps | `get_indicator_values` (`ATR`, `ROC`, `BollingerBands`, …) on M1 / H1 / D1 - check `warnings` | klines |
| Depth at 10 / 50 bps, impact at size, imbalance | - (not exposed) | order book endpoint |
| 24 h / 7 d volume, trade count | - | ticker, klines, trades |
| Data reliability | `get_session_log` reconnects; `lastTick`; strategy log `Max Delay` lines | - |
| Executed slippage for symbols already traded | `get_order_history` (`slippageOpen/Close`) | - |

Formulas: `references/liquidity-calculations.md` and `references/volatility-calculations.md`.

## Workflow

1. Ask (or take from the strategy) the **intended order size** per venue, in coins and USD. Without it, scan at the
   strategy's current `Lots` / `Lots1/2` and say so.
2. Measure each candidate on each venue it would trade (both legs for Hedge), keeping sources apart.
3. **Liquidity safety test** per venue: depth at size, entry slippage, exit slippage, spread cost, impact, maximum
   recommended size, stressed liquidation cost. Fail -> excluded at that size (show the size that would pass).
4. **Exclude** per `references/liquidity-calculations.md` (not tradable, too thin, spread above expected edge, stale
   or gappy data, abnormal gaps, one leg only). High reported volume never overrides a thin book.
5. **Score and rank** (`references/volatility-calculations.md`): edge proxy minus cost, times reliability; only
   measured inputs. Show the inputs beside the score.
6. **Report** the ranked table (`references/report-templates.md`: data time, exchange, market type, metrics,
   explanation), the excluded list with reasons, and what was UNKNOWN.

## Error handling

- No candles (`warnings`: collection off / no candles): volatility UNKNOWN from SharpTrader; use public klines or ask
  the user to switch candle collection on for that symbol and timeframe in SharpTrader.
- No web access: depth and volume UNKNOWN - the scan can still rank by spread, volatility and executed slippage, but
  the result says the liquidity safety test is incomplete and no size recommendation is given.
- Public data older than a few minutes: label it with its time; never call it current.
- Rate limits: a few public calls per symbol, not a crawl.

## Examples

- "Which coins on my Bybit and OKX sessions are good for the hedge strategy at 20k USD per leg?" -> both legs,
  depth at 20k, impact, stressed exit; rank by edge minus 4-fill cost.
- "Is DOGE liquid enough for my latency strategy?" -> slow venue's book at the row's `Lots`, spread vs `DiffToOpen`,
  executed slippage history.
- "Find the most volatile coins" -> explain the scan ranks by executable edge, then show volatility with liquidity
  next to it.

## References

`references/liquidity-calculations.md`, `references/volatility-calculations.md`, `references/exchange-connectors.md`,
`references/symbol-normalization.md`, `references/mcp-tool-signatures.md`, `references/report-templates.md`,
`references/data-rules.md`, `references/safety-and-approval.md`.
