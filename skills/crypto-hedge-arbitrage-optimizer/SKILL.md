---
name: crypto-hedge-arbitrage-optimizer
description: Validates, analyses and improves SharpTrader Hedge arbitrage strategies (type Hedge - two legs on two crypto sessions, opened in opposite directions when prices diverge and closed when they converge) for spot vs spot, spot vs perpetual, perpetual vs perpetual and futures - hedge ratio and exposure, margin and inventory, entry and exit thresholds against four-fill costs and funding, first- and second-leg execution, unhedged time, partial and failed hedges - and proposes small changes for approval. Flags any unmatched leg at once with its exposure and safe options. Use it when the user asks about a hedge strategy's results, thresholds, legs, open methods, funding, an unhedged or hanged deal, or wants to set up or optimise a two-leg crypto arbitrage. Never places hedge orders or changes settings without explicit approval.
compatibility: Needs SharpTrader's MCP server (Read tools; applying an approved change also needs the Settings group). Funding rates and margin come from the exchanges or the user.
---

# Crypto Hedge arbitrage optimizer

Read `references/data-rules.md` and `references/safety-and-approval.md` first. Settings:
`references/settings-hedge.md`; method: `references/hedge-optimization.md`; sizes and ratios:
`references/contract-specs.md`; exposure: `references/risk-calculations.md`.

## Tools

| Need | Tool |
|---|---|
| The strategy and pairs | `list_strategies` (type `Hedge`), `get_strategy_settings` (`FXSession1Name`, `FXSession2Name`, `openMethod`, `closeMethod`, limits), `get_strategy_instruments` (`PairsList`, groups `orderMngOptSide1/2`, lists `lstOCLayers`) |
| Sessions, balances | `list_sessions` |
| Open legs now | `get_orders` `state: open` (strategy) |
| Deals history | `get_order_history` (strategy), `get_strategy_log` `contains` "Closing deal", "Hanged deal", "blocked", "rejected", "Limit order failed", "partially", "Max Delay" |
| Current differences | `get_strategy_instruments` `live: true` (`CurrDiff1/2`, `CurrSpread1/2`), sampled |
| Apply an approved change | `update_strategy_instruments` (pair values, any time) / `update_strategy_settings` (general, stopped) |

## Workflow

1. **Unmatched legs first.** Net the open legs per pair (`references/hedge-optimization.md`, Failed hedges). Any
   residual -> stop the analysis and report it as CRITICAL: remaining quantity, exposure, loss at 1 / 3 / 10 %
   moves, margin (UNKNOWN unless the user gives it), what SharpTrader's log shows it is doing, and the options in the
   order of `references/safety-and-approval.md` (Emergencies). Do not place or suggest placing a hedge order yourself.
2. **Snapshot** the settings (`references/history-snapshots.md`).
3. **Validate the setup** per pair: both sessions CONNECTED; symbols probe OK; same base coin; hedge ratio of
   `Lots1`/`Lots2` in coins (VALID / WARNING / INVALID / UNKNOWN); directions allowed by inventory and account
   (`AllowBuy*`/`AllowSell*` vs spot holdings and margin); `Offset`/`RecalcOffsets` for USDT/USD or spot/perp basis;
   sizes within min/max and the books' safe size (`references/liquidity-calculations.md`); funding on perpetual legs
   (public funding rate, labelled); exposure caps (`MaxDealsAtTheSameTime`, `MaxLotSizeTotal`, `VolumeLimit1/2`);
   stale-data guards (`MaxDelay1/2`); `MaxErrors` / `AutoUnblockSeconds`. Liquidation risk: only with the leverage
   and margin the user confirms.
4. **Rebuild hedge cycles** (`references/hedge-optimization.md`): per deal, first- and second-leg execution time,
   unhedged time, partial fills, rejections, slippage per leg, fees (recorded or estimated), funding (estimated),
   net, residual. Distribution of unhedged time (p50 / p95 / max) and the hanged-deal count.
5. **Economics**: gross capture (entry + exit difference) vs four-fill costs + funding; thresholds
   (`DiffToOpen` + `DiffToClose`) vs costs.
6. **Find the highest-impact issue** (hedge completion before frequency): unhedged time, hanged deals, blocks,
   thresholds below costs, slippage at size, basis drift.
7. **Propose one change** with evidence, rollback, success criterion and test plan (pair `EmulatorMode` on a clone,
   emulator slippage set to the measured slippage). `Lots1` and `Lots2` change only together, keeping the ratio.
8. **Only on explicit approval** apply, read back, record, evaluate later.

## Rules

- Reliable hedge completion beats trade frequency.
- Never: per-leg stops on a running hedge unless the user designed it; `VirtualMode1/2` on a live pair;
  `RandomClose`; mixer settings as an optimisation; a leg-first method without measuring both legs' fill times.
- Spot legs cannot sell coins they do not hold; say when inventory must be rebalanced (a transfer is the user's job).

## Error handling

- Pair blocked (log "Hedging pair was blocked"): give the reason from the log; balance / "trade disabled" blocks
  need the user, error blocks may clear with `AutoUnblockSeconds` if the cause was transient.
- Deals cannot be matched cleanly (orders without comments, manual closes): show the unmatched orders; residual
  check still uses net coins per symbol and session.
- Funding or fees unavailable: show capture and costs separately and the break-even funding rate instead of a net.

## Examples

- "My Binance-OKX ETH hedge shows profit in SharpTrader but my account balance fell" -> fees and funding not recorded,
  hedge ratio units, four-fill costs.
- "There is a hanged deal on pair 3" -> residual check first, exposure, what SharpTrader did, options.
- "Should I open the slow leg first?" -> leg fill-time distributions; OPEN_BOTH vs OPEN_1LEG/OPEN_2LEG on an
  emulator clone.

## References

`references/settings-hedge.md`, `references/hedge-optimization.md`, `references/contract-specs.md`,
`references/risk-calculations.md`, `references/execution-metrics.md`, `references/liquidity-calculations.md`,
`references/history-snapshots.md`, `references/report-templates.md`, `references/mcp-tool-signatures.md`,
`references/data-rules.md`, `references/safety-and-approval.md`.
