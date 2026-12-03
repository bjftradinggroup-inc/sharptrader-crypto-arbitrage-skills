---
name: crypto-strategy-settings-optimizer
description: Reads every setting of SharpTrader's crypto Latency (OneLeg) and Hedge strategies, maps which settings drive trade frequency, entry and exit quality, size, execution risk, slippage, holding time, hedge completion, drawdown and net profit, relates current values to measured results without confusing correlation with cause, and runs a controlled improvement loop - snapshot, one targeted change, expected benefit and downside, approval, test (emulator clone or backtest), before/after comparison, keep or revert. Use it when the user asks to optimise, tune or review strategy settings, asks which parameter to change, wants a parameter table with proposals, or wants to evaluate a change made earlier. Never modifies live settings without explicit approval.
compatibility: Needs SharpTrader's MCP server (Read tools; Settings group only to apply an approved change). Backtests are run by the user in SharpTrader.
---

# Crypto strategy settings optimizer

Read `references/data-rules.md` and `references/safety-and-approval.md` first. The knowledge base of every setting
(exact name, type, default, change rule, choices, optimisation range, what it does, tuning notes) is
`references/settings-kb.json`, with readable versions `references/settings-latency.md` and
`references/settings-hedge.md`. Current values come only from SharpTrader, live.

## Parameter dependency map

| Outcome | Latency (OneLeg) settings | Hedge settings |
|---|---|---|
| Trade frequency | `DiffToOpen`, `MinMove`/`TrendIntervalMs`/`CooldownMs`, `TradePause`, spread gates, `MaxDelay`, time window, news filter, `allowedDirection` | `DiffToOpen`, `lstOCLayers`, `TradePause`, spread gates, `MaxDelay1/2`, `JumpCheck*`, `Allow*`, time windows |
| Entry quality | `DiffToOpen`, `CalcMethod`, `IncludeSpreadInDiffCalc`, `usedPrice`, offsets / `OffsetCalc`, `DiffLimit`, `MinMove` | `DiffToOpen`, `Offset`/`RecalcOffsets`, `MaxDiffToOpen`, `MaxOffsetDeviationOpen`, `JumpCheck*`, `CheckQuantity*` |
| Exit quality, holding time | `StopLoss`, `TakeProfit`, `MinProfit`, `TrailingStep`, `TrailingUnits`, `OrderLifeTime`, `ReverseFactor`, `TrailPause`, `MinOrdLifetime`, exit-by-entry-quality factors | `DiffToClose`, `OrderLifeTime` (minimum), `MinProfit`, `MaxProfit`, `minProfitDiff`/`trailingStepDiff`, `DynamicClose`/`Target`, `closeMethod` |
| Position size | `Lots`, `LotType`, `randomLots` | `Lots1`, `Lots2`, layers' lots, `TradeOnlyAvailableQuantity*` |
| Execution risk, slippage | `OpenWithLimitOrders`, `LimitOrdersTypeOpen`, `Slippage`, `MaxSpreadSlow/Fast`, `usedPrice`, `checkMaxSlippage`, `checkMaxExecutionTime` | `openMethod`, `OpenWithLimitOrders1/2`, `SentMarketIfLimitFails1/2`, `SlippageOpen/Close1/2`, `MaxSpread1/2` |
| Hedge completion | - | `openMethod`, `closeMethod`, limit vs market per leg, `SentMarketIfLimitFails*`, `TTL1/2`, `IgnoreTriggers*` |
| Drawdown, exposure | `MaxAccumulatedLots`, `EnableEquityControl` + limits, equity manager, `MaxConsecutiveLoseOrders`, `MaxErrors` | `MaxDealsAtTheSameTime`, `MaxLotSizeTotal`, `VolumeLimit1/2`, `MaxErrors`, equity manager |
| Net profitability | all of the above through costs: fees (`Comission` display only), funding (Hedge), slippage | |

Never tune settings marked NO EFFECT in the knowledge base; leave UNKNOWN ones unchanged.

## Workflow (the controlled loop)

1. **Snapshot** all settings of the strategy (general + rows) into the history (`references/history-snapshots.md`);
   load earlier snapshots, recommendations and evaluations if the user has them.
2. **Recent performance**: `get_performance` and `get_order_history` (default 14 days) with the execution and cost
   breakdown (use `crypto-execution-quality-analyzer` / `crypto-arbitrage-performance-analyst` methods).
3. **Relate settings to results**: compare rows (symbols) or strategies with different values, periods before and
   after recorded changes, signals blocked by each gate in the log. Label each link "association" unless an
   experiment showed it.
4. **Highest-impact issue**: the one costing the most money per day with the clearest evidence.
5. **One small targeted change** (one setting, or a pair that must move together like `Lots1`/`Lots2`), within the
   optimisation range SharpTrader shows unless the evidence says otherwise. State expected benefit, downside, effect
   on risk, trade frequency and costs, confidence (low / medium / high) and the evidence.
6. Present the optimisation table:

   | Parameter | Current Value | Proposed Value | Reason | Expected Impact | Risk |
   |---|---|---|---|---|---|

   plus confidence, change rule (any time / strategy stopped), rollback values, success criterion, test plan.
7. **Approval** of that exact change. Then the test the user chose: emulator clone (`clone_strategy` + emulator mode,
   each step approved), a backtest the user runs (give period, out-of-sample period, ranges), or live with the
   rollback ready.
8. **Compare before / after** on comparable windows (same hours, similar volatility, enough trades); verdict keep /
   revert / inconclusive; record it. Claim an improvement only from this comparison.

## Avoid

- Several changes at once; tuning to the last few days (overfitting); chasing gross profit while costs or risk grow;
  removing protections; settings that change the strategy's nature (`ReverseTrading`, `randomClose`, mixer).

## Error handling

- Settings group off: recommendations still work; applying needs the user to tick Settings in SharpTrader (or do it
  in the strategy window).
- `update_*` refused: nothing changed (all-or-nothing); report the message; common causes: the strategy's window is
  open, a `stopped` setting while running, a value outside its choices.
- "Saved: false" in the result: the change is in memory and saved at exit; tell the user.

## Examples

- "Optimise my hedge strategy" -> snapshot, results, dependency map, one proposal with the table.
- "Which parameter should I change first on my latency bot?" -> highest-impact issue with evidence.
- "I raised DiffToOpen last week, did it help?" -> before/after windows from history, verdict.

## References

`references/settings-kb.json`, `references/settings-latency.md`, `references/settings-hedge.md`,
`references/latency-optimization.md`, `references/hedge-optimization.md`, `references/history-snapshots.md`,
`references/report-templates.md`, `references/mcp-tool-signatures.md`, `references/data-rules.md`,
`references/safety-and-approval.md`.
