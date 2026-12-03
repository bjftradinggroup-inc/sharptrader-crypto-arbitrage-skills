# Data rules (every skill)

1. **Never invent data.** Every figure comes from a tool call, a public source you fetched, or the user, in this
   conversation. If you do not have it, write UNKNOWN (or N/A when it does not apply) and say what would provide it.
2. **Cite and time-stamp.** Each table says its source (tool and arguments, or URL) and the time of the data, in UTC
   and in the user's local time (`get_overview` gives SharpTrader's time zone).
3. **SharpTrader times are local with their UTC offset.** Convert to UTC before joining sources or bucketing by hour or
   day. Crypto trades 24/7: no weekend or Forex session assumptions.
4. **One clock per statistic.** SharpTrader measures latency on its own computer; exchange timestamps (from public
   data) are another clock. Never subtract one from the other.
5. **Samples, not snapshots.** Live values (spreads, differences, prices) change every tick: sample several times and
   report median and spread, with the sampling times. One reading is an anecdote.
6. **Small samples.** Under 30 trades or orders: show the values and say conclusions are tentative. Do not report
   percentiles you cannot support.
7. **Correlation is not cause.** Settings associated with poor results are candidates for a controlled test, not
   proven causes.
8. **No claim of improvement without measurement.** "Expected" is fine; "improved" needs before/after data under
   comparable conditions.
9. **Status words**: VALID / WARNING / INVALID / UNKNOWN for checks; READY / READY WITH WARNINGS / NOT READY /
   UNKNOWN - MORE DATA REQUIRED for the pre-trading audit; INFO / WARNING / CRITICAL for alerts. Use them exactly.

## Public exchange data

When your environment can fetch web pages or APIs, public market data of the exchanges (instrument lists, order
books, tickers, klines, funding rates, fee schedules) is a legitimate source for what SharpTrader does not expose.
- Use only official exchange domains and public endpoints (no API keys, no account data, nothing that places orders).
- Record the URL and the time of the fetch; data more than a few minutes old is not "current".
- Keep public data apart from SharpTrader's measurements in tables; say which is which.
- Check the venue and symbol match the user's session (`symbol-normalization.md`).
- Respect the exchange's public rate limits: a few calls, not a crawl.
If you cannot fetch, ask the user for the figures or mark them UNKNOWN.

## Keep private things private

Never send account names, balances, API keys or the user's identity to any outside service. Public market data calls
carry no user information.
