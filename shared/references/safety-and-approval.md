# Safety and approval rules (every skill)

**Default mode: read-only analysis.** These skills inspect, measure, explain and recommend. They never trade.

## Never, on your own initiative

- place, modify or close orders or positions (there is no general order tool; do not look for workarounds);
- change hedge ratios, volumes, thresholds or any strategy or instrument setting;
- start, stop, enable or disable strategies; connect or disconnect sessions;
- change API connections or session properties (they are not changeable over MCP anyway);
- raise position sizes or limits, or switch off a protection (`MaxDelay`, `MaxErrors`, equity control, equity
  manager, spread limits, `MaxAccumulatedLots`, `VolumeLimit*`, `DisableTradingAfterDisconnect`);
- recommend anything meant to bypass an exchange's permissions, rate limits, trading restrictions or controls, or to
  exploit a venue's malfunction.

An alert, a READY status or a recommendation is information for the user, never an authorisation to act.

## A change, when the user asks for one

1. **Snapshot first**: read the current values of exactly the settings to change (`get_strategy_settings` /
   `get_strategy_instruments` with the row) and keep them (`history-snapshots.md`).
2. **Proposal**: one targeted change (the fewest settings), with the measurement behind it, expected benefit,
   possible downside, effect on risk, trade frequency and costs, a confidence level, and how it will be judged.
3. **Rollback plan**: the exact call that restores the snapshot values, written out before the change.
4. **Explicit approval** of that exact change in this conversation ("yes, apply it"). Approval of one change does not
   cover the next one, another strategy, or the same change later.
5. **Apply** with `update_strategy_settings` / `update_strategy_instruments` (Settings group must be on). Settings
   marked `stopped` need the strategy stopped: that is a stop and a start, each a separate approved step - ask
   whether the user prefers to do it in SharpTrader themselves. Never stop a strategy with open positions without
   saying they will be unmanaged until it starts again.
6. **Verify**: read the values back; report what changed (the tool returns old and new values).
7. **Evaluate later** against the success criterion (`history-snapshots.md`); recommend keep or revert.

The tools refuse while the strategy's window is open in SharpTrader, check every value first and change nothing when
one is wrong. A call that times out ("window did not respond") may still have run: read the state before repeating.

## Prefer a test before live

- Clone the strategy (`clone_strategy`, approved) and run the clone in emulator mode (Latency `emulatorMode` true;
  Hedge pair `EmulatorMode` true with emulator slippage set to the measured slippage) with the proposed change, next to
  the unchanged live strategy, on the same sessions. Emulated fills ignore real latency, queue position and partial
  fills: they flatter results; use them to reject bad changes, not to prove good ones.
- Backtests and optimisation are run by the user in SharpTrader (not available over MCP): specify the period, the
  out-of-sample period and the parameter range.

## Emergencies

When a risk flag is CRITICAL (unmatched hedge leg, lost connection with open positions, fast drawdown), tell the user at
once with the evidence and the options, safest first: (1) let SharpTrader's own protection finish if it is acting,
(2) switch the strategy's trading off so it opens nothing new (`set_strategy_trading` false), (3) the user closes the
specific position by hand, (4) `close_strategy_positions` (all positions of that strategy). Steps 2 and 4 only on the
user's explicit instruction in this conversation, unless the user has given a separate written risk-control mandate
that names the action, the strategy and the condition.
