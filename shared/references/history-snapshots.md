# History: snapshots, recommendations, experiments

The skills "learn" only in this sense: each review reads the recorded history and the new results, and updates its
analysis and recommendations. There is no model training. Never claim the system has retrained itself.

## Where history lives

SharpTrader keeps orders, logs and settings, but not your analyses. Keep a history folder when your environment can
write files (Claude Code, Claude Desktop with file creation on): `sharptrader-crypto-history/` in the working folder, or
the folder the user names. Without file access, end each review with the snapshot as a JSON block and ask the user to
save it, and ask for the previous one at the start of the next review. Say which of the two you are doing.

Files (JSON Lines, one record per line, UTC times, never edited - only appended):

| File | One record per |
|---|---|
| `settings.jsonl` | strategy settings snapshot: strategy id, label, type, time, `general` values, instrument/pair rows' values |
| `connections.jsonl` | sessions snapshot: name, quote/trade connection types, status, ping, averages |
| `mappings.jsonl` | mapping verdicts: strategy, row, fast/slow or leg symbols, verdict, reason |
| `results.jsonl` | period results: period, strategy, session, symbol, trades, net, costs, execution stats |
| `recommendations.jsonl` | id, time, skill, finding, proposed change (setting, old, new), evidence, confidence, success criterion, status (proposed / approved / rejected / applied / reverted / kept) |
| `changes.jsonl` | applied changes: recommendation id, time, tool call, old and new values as returned, who approved |
| `evaluations.jsonl` | recommendation id, before window, after window, metric values, verdict (keep / revert / inconclusive) |
| `alerts.jsonl` | time, level, what, where, evidence, status |

Snapshot `settings` before every analysis that recommends a change and before every applied change: a change can then
always be undone to the recorded values.

## Controlled experiments

1. One change at a time per strategy (or a clone in emulator mode beside the live one).
2. Success criterion fixed before the change: e.g. "net per day after estimated fees, 7 days, not worse than -10 % of
   baseline, and adverse slippage down".
3. Comparable windows: same length, same hours (UTC), similar volatility (ATR % within +-30 %); note market events.
4. Minimum sample: at least 30 trades after the change, or say "inconclusive".
5. Verdict: keep, revert (with the rollback values from `changes.jsonl`), or extend the test.
6. Out-of-sample: a parameter tuned on one period is checked on a later one before it is called better.

## Deterioration loop

When execution or results deteriorate: (1) which venue or symbol; (2) cause class - connectivity, liquidity,
volatility, API limits or configuration (each with its evidence); (3) the settings most related; (4) the smallest safe
change; (5) expected benefit and risk; (6) approval; (7) evaluation after enough new trades.
