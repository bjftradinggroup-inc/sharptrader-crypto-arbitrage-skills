---
name: crypto-symbol-mapping-validator
description: Checks every instrument a SharpTrader Latency (OneLeg) or Hedge strategy trades on crypto exchanges for unsafe mappings - wrong or missing symbols, BTCUSDT vs BTCUSD without conversion, spot vs perpetual, linear vs inverse, contract size and volume units, tick size and Digits, minimum quantity and step, settlement currency, reversed pairs - and computes the Hedge pair's real hedge ratio. Gives VALID / WARNING / INVALID / UNKNOWN per row with the exact mismatch and correction. Use it before starting a strategy, after any instrument or mapping change, when trades go the wrong way or are rejected for size, when a hedge does not hedge, or whenever the user asks to check symbols, mappings, lot sizes or hedge ratios. Read-only - it never changes a mapping.
compatibility: Needs SharpTrader's MCP server (Read tools). Contract specifications come from the exchanges' public data or the user.
---

# Crypto symbol mapping validator

Read `references/data-rules.md` and `references/safety-and-approval.md` first. This skill never modifies a mapping
or a setting; corrections are proposals for the user (Mapping, sessions and adding rows are only editable in the
strategy window anyway).

## Tools

| Step | Tool |
|---|---|
| Strategies to check | `list_strategies` (types `OneLeg`, `Hedge`) |
| Latency mapping | `get_strategy_settings` -> `FastSessionName`, `SlowSessionName`, `Mapping`, `suffix` |
| Latency rows | `get_strategy_instruments` collection `lstInstruments` -> `Name`, `Digits`, `Lots`, `LotType`, `DiffUnits`, offsets, `Comment` |
| Hedge legs | `get_strategy_settings` -> `FXSession1Name`, `FXSession2Name`, `openMethod`; `get_strategy_instruments` collection `PairsList` -> `SymbolNameOn1/2`, `Lots1/2`, `Offset`, `RecalcOffsets`, `diffInputMethod`, `Allow*`, `LeverageOpen1/2` |
| Symbol exists in a session | `get_indicator_values` probe (`references/symbol-normalization.md`) |
| Connector type of each session | `list_sessions` (`quoteConnection`, `tradeConnection`) + the exchange confirmed with the user |
| Prices for exposure in USD | `get_strategy_instruments` `live: true` |

## Workflow

1. For each strategy and row, **resolve the symbols**: Latency fast symbol = `Name` on the fast session; slow symbol =
   the `Mapping` line for it, else `Name` without `/` + `suffix`. Hedge: `SymbolNameOn1` on session 1,
   `SymbolNameOn2` on session 2.
2. **Probe** each symbol in its session. Missing -> INVALID ("not in session").
3. **Canonicalise** both sides (`BASE/QUOTE:TYPE`, `references/symbol-normalization.md`); the session's connector
   decides spot vs perpetual vs futures (`references/exchange-connectors.md`).
4. **Collect contract specs** for every traded symbol (`references/contract-specs.md`): contract size, linear /
   inverse, tick size, quantity step, min quantity, min notional, max order size, margin and settlement currency,
   funding. Source each one. A critical field you cannot obtain -> UNKNOWN, and the row cannot be VALID.
5. **Run the checks** per row:

   | Check | INVALID when | WARNING when |
   |---|---|---|
   | Same base asset (aliases: XBT = BTC; `1000`-prefixed tickers scaled) | different coins | |
   | Quote currency | coin quote vs fiat/stablecoin quote | USDT vs USD / USDC with no offset (Latency `SlowBid/AskOffset` or `OffsetCalc`; Hedge `Offset` or `RecalcOffsets`) |
   | Product | inverse vs linear used as if equal size | spot vs perpetual (basis, funding) without offsets; dated future past expiry |
   | Direction (Hedge) | legs could open in the same direction; spot leg allowed to sell without inventory (`AllowSell*` on spot) | |
   | Digits (Latency) | Digits differs from the slow symbol's price precision | |
   | Volume | `Lots` below min quantity, off step, or in the wrong units for the connector | `LotType` 1 (Balance %) on crypto: 0.01 rounding |
   | Hedge ratio | ratio error >= 5 % or legs same side | ratio error > one quantity step and < 5 % |
   | Duplicates | two rows on one slow symbol with the same `Comment` | |
   | Permissions | user says the market is not enabled for the key | not confirmed |
6. **Hedge ratio** (`references/contract-specs.md`): convert `Lots1`, `Lots2` to coins with each connector's unit and
   contract value, compare, show the residual in coins and USD at the current price. Inverse legs: say the ratio only
   holds at today's price.
7. **Report** one row per strategy row with VALID / WARNING / INVALID / UNKNOWN, the exact mismatch, and the
   correction (what the user changes in the strategy window, or the `update_strategy_instruments` values a change
   would need - only proposed, never applied here). Any INVALID or critical UNKNOWN -> "Not safe for live trading"
   for that row.

## Error handling

- Probe errors other than "no symbol" (session unknown, server busy): mark UNKNOWN and say why.
- Strategy window open in SharpTrader: reading still works; mention it for later changes (changes are refused while
  the window is open).
- More than ~30 rows: check all, report INVALID and WARNING rows in full and VALID ones as a count with a list.

## Examples

- "Check the mappings of my BTC latency strategy before I start it" -> Latency resolution, probes, specs, verdicts.
- "My hedge between Binance futures and OKX swap is losing on every BTC move" -> hedge ratio: Binance in coins vs OKX
  in contracts of 0.01 BTC; `Lots1 0.05` / `Lots2 0.05` holds 0.05 vs 0.0005 BTC -> INVALID, correction `Lots2 5`.
- "Can I map BTCUSDT on Bybit to BTCUSD on Kraken?" -> WARNING: USDT/USD basis needs an offset; show the measured
  basis.

## References

`references/symbol-normalization.md`, `references/contract-specs.md`, `references/exchange-connectors.md`,
`references/settings-latency.md`, `references/settings-hedge.md`, `references/mcp-tool-signatures.md`,
`references/report-templates.md`, `references/data-rules.md`, `references/safety-and-approval.md`.
