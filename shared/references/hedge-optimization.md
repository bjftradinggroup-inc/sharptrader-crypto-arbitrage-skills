# Hedge strategy (type `Hedge`) on crypto: analysis and optimisation

Settings: `settings-hedge.md`. Each pair row trades leg 1 on session 1 and leg 2 on session 2 in opposite
directions when their prices differ enough, and closes both when the difference reverses.

## Supported combinations

Any two crypto sessions SharpTrader can trade (`exchange-connectors.md`): spot vs spot, spot vs perpetual, perpetual
vs perpetual, futures vs futures, across exchanges or on one exchange. What each needs:

| Combination | Needs | Main extra cost / risk |
|---|---|---|
| Spot vs spot | coins on the selling venue, quote currency on the buying venue; `Allow*` only in directions the inventory allows | inventory drifts to one venue; transfers are slow and cost fees |
| Spot vs perpetual | spot inventory or quote balance; perpetual margin | funding on the perpetual leg; the perpetual premium (basis) moves the difference |
| Perpetual vs perpetual | margin on both; same coin, linear vs linear ideally | funding difference between venues; liquidation of one leg in a fast move |
| Futures vs futures / dated | margin; same expiry or a planned roll | convergence at expiry; roll cost |

Only propose a combination when both sessions exist, both symbols probe OK and the user's accounts allow the
direction (spot short selling is not available without margin borrowing).

## A deal's economics

```
entry difference  = CurrDiff at the open (Bid_sold - Ask_bought - Offset)       e.g. +0.30 %
exit difference   = reverse CurrDiff at the close                                e.g. -0.05 %
gross capture     = entry + exit  (the offset cancels)                           +0.25 %
costs             = 4 x taker fee (2 legs x open and close) + slippage of 4 fills + funding while open
net               = gross capture - costs
```
- Thresholds: `DiffToOpen + DiffToClose > 4 x fee + expected slippage of 4 fills + expected funding` (all in the
  same units; Percent/`dimPercents` is the easiest). With 0.05 % taker per fill and 0.02 % slippage per fill, costs are
  0.28 %: `DiffToOpen 0.30` with `DiffToClose -0.05` (capture 0.25 %) loses on average.
- `dimCurrency` builds commission (`TradeComission1/2`, % of value) into the difference itself.
- Funding (perpetuals): `funding cost = position value x funding rate x number of funding times held`; a long pays
  when the rate is positive, a short receives it (venue rules vary - check them). Holding a perpetual leg across
  funding times can cost or earn more than the capture.

## Hedge cycles from the data

There is no deal list over MCP; rebuild deals from orders and the log:
1. `get_order_history` (and `get_orders` `open`) for the strategy: the orders of leg 1 carry the pair's `Comment1`,
   leg 2 `Comment2`; each leg's open has a matching close (closing side, same volume).
2. Pair leg-1 and leg-2 opens by time (the closest opens within a few seconds of each other, opposite sides).
3. The log names deals by id: `Closing deal`, `Hanged deal … detected and will be closed`, `Deal … was rejected`,
   `Hedging pair was blocked after N consecutive errors`, `Limit order failed, sending market`, `partially`.

Per deal compute:

| Measure | From |
|---|---|
| first-leg and second-leg execution time | `executionMsOpen` of each leg |
| time between the two fills (unhedged time) | difference of the two fills' `openTime` |
| partial fills | `filledVolume` vs `volume`; log `partially` |
| slippage per leg | `slippageOpen`, `slippageClose` |
| gross / net PnL | sum of both legs' `profit` (+ `commission`), fees estimated when not recorded |
| holding time | first open to last close |
| residual | coins of leg 1 minus coins of leg 2 (`contract-specs.md`) after both fills |

Report the distribution of unhedged time (median, p95, max) - it is the main risk of the strategy.

## Failed hedges (one leg filled, the other not)

SharpTrader handles them itself: a deal with one leg filled and the other leg missing is a **hanged deal** - it
logs `Hanged deal <id> detected and will be closed`, closes the filled leg, then logs `was closed`, and may block the
pair. Your job is to **verify** that this happened and that nothing is left:

1. `get_orders` `state: open` for the strategy: for each pair, net the legs (coins, signed by side). Expected: equal
   and opposite. Anything else is **unmatched exposure**.
2. For an unmatched quantity q coins at price P: exposure = q x P; loss for an adverse move of k % = q x P x k / 100.
   Show k = 1, 3 and 10 % (crypto moves 10 % in hours on bad days).
3. Margin and liquidation are not exposed: ask the user for available margin, or say UNKNOWN.
4. Recommend, in order of preference: let SharpTrader's own handling finish (if the log shows it is closing);
   switch the strategy's trading off (`set_strategy_trading` false) so no new deals add to it; ask the user to close
   the residual by hand in SharpTrader or on the exchange; `close_strategy_positions` closes **all** the strategy's
   positions, both legs of every deal - only on the user's explicit instruction.
   Never place a hedge order yourself.

## Recommendation patterns

| Measured | Candidate change | Watch out |
|---|---|---|
| Unhedged time p95 high with `OPEN_BOTH` on a slow REST leg | WebSocket orders for that leg if available; or a leg-first `openMethod` with the slower / thinner leg first | leg-first adds the first leg's fill time to the deal but avoids a naked second leg |
| Many `Hanged deal` lines on one leg | that leg's `OpenWithLimitOrders1/2` off, or its `SentMarketIfLimitFails1/2` on; check liquidity at `Lots1/2` | a missed limit is the usual cause |
| Pair blocked by errors repeatedly | find the rejection reason in the log first; `AutoUnblockSeconds` only for transient errors | each cycle costs `MaxErrors` rejected orders |
| "balance" / "funds" blocks | inventory or margin: rebalance (user), lower `Lots`, `Allow*` directions that match inventory | never unblocked automatically |
| Net negative, capture below costs | raise `DiffToOpen` or `DiffToClose` toward cost coverage | fewer deals; longer holding = more funding |
| Slippage grows with size | `TradeOnlyAvailableQuantity1/2`, `CheckQuantity1/2`, smaller `Lots` (both legs in ratio) | |
| Basis drift (spot vs perpetual, USDT vs USD) | `RecalcOffsets` on, `MaxOffsetDeviationOpen` | a fixed `Offset` goes stale |
| One-tick spikes trigger deals that lose | `JumpCheckEnabled`, `MaxDiffToOpen` | |
| Exposure grows in bursts | `MaxDealsAtTheSameTime`, `MaxLotSizeTotal`, `VolumeLimit1/2` | |
| Stale legs | `MaxDelay1/2` from measured tick gaps | |

Change `Lots1` and `Lots2` only together, keeping the ratio (`contract-specs.md`). Never: per-leg stops
(`orderMngOptSide*`) on a running hedge without the user designing it; `VirtualMode1/2` on a leg (the pair stops being a
hedge); `RandomClose`; the mixer settings.
