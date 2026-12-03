# Pre-trading audit (before a crypto Latency or Hedge strategy starts)

Read-only. Run each check, record evidence, give each a status (PASS / WARNING / FAIL / UNKNOWN), then the final
status. Use the table in `report-templates.md`.

| # | Check | How | FAIL when | UNKNOWN when |
|---|---|---|---|---|
| 1 | Exchange connections | `list_sessions`: every session the strategy uses has quotes and trading CONNECTED (the fast feed: quotes only) | any not CONNECTED | - |
| 2 | API permissions | user confirms trading enabled for the market (spot / futures), withdrawals disabled on the key, IP whitelist | user reports trading not enabled | not confirmed |
| 3 | Account eligibility | user confirms account type, region, futures permission, position mode (one-way / hedge) | market not allowed for the account | not confirmed |
| 4 | Market data status | `lastTick` recent; live values sampled 3+ times move; no reconnect storm in `get_session_log` | data frozen | - |
| 5 | REST / WebSocket / FIX suitability | `exchange-connectors.md` vs the session's types; execution and freshness figures | fast feed polled over REST for a Latency strategy | - |
| 6 | Symbol mappings | `crypto-symbol-mapping-validator` | any INVALID | any critical field UNKNOWN |
| 7 | Contract specifications | `contract-specs.md` fields for every traded symbol | `Lots` below min quantity / off step; Digits wrong | spec not obtained |
| 8 | Trading fees | user's fee tier; `Comission` / `TradeComission*` set so displayed net is net | - | tier unknown (WARNING if estimated) |
| 9 | Position sizes | `Lots` / `Lots1/2` vs balance, min/max size, hedge ratio | hedge ratio INVALID; size beyond the book's safe size | - |
| 10 | Available margin / balances | `list_sessions` balance/equity; user for margin | balance too small for one order (+ the other leg) | margin not exposed and not given |
| 11 | Order book liquidity | `liquidity-calculations.md` at the intended size, both legs | cannot fill within the impact budget | depth not obtainable |
| 12 | Volatility conditions | `volatility-calculations.md`; `get_news` | extreme event in progress (WARNING) | no candles |
| 13 | Strategy settings | `get_strategy_settings` / `get_strategy_instruments` vs the settings reference; no NO-EFFECT reliance | `randomClose` on; S/L 0 with trailing expected; `MaxSpread*` 0; `DiffLimit` negative | - |
| 14 | Execution risk controls | `MaxDelay(1/2)` > 0, `MaxErrors` > 0, exposure caps set, `DisableTradingAfterDisconnect` considered, equity control or equity manager on | no stale-data guard and no exposure cap | - |
| 15 | Existing open exposure | `get_orders` open for these sessions | unmatched hedge legs; positions of a stopped strategy | - |
| 16 | Exchange trading restrictions | symbol status (trading / halted / reduce-only), maintenance notices (public status page) | symbol halted / reduce-only | not checked |
| 17 | Expected transaction costs | fees + spread + impact + slippage per round trip (per deal for Hedge: 4 fills) | - | inputs missing |
| 18 | Expected net profitability | thresholds vs costs (`latency-optimization.md`, `hedge-optimization.md`); recent net after estimated costs if history exists | thresholds below costs | no history and no cost inputs |

## Final status

- **READY**: all PASS.
- **READY WITH WARNINGS**: no FAIL, some WARNING; list them with their consequence.
- **NOT READY**: any FAIL; list what must change and who changes it.
- **UNKNOWN - MORE DATA REQUIRED**: no FAIL, but a critical check (1, 6, 7, 9, 11, 14, 15, 18) is UNKNOWN.

Always end with: "This is a technical readiness assessment, not an authorisation to trade." Never start a strategy as a
result of the audit.
