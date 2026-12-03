# Report templates

Every report starts with the header and ends with the open questions. Tables keep the column names below so reports
from different days compare line by line. UNKNOWN / N/A where data is missing - never blank, never guessed.

## Header (all reports)

```
SharpTrader crypto arbitrage - <report name>
Data time: <UTC> (<local, SharpTrader time zone>)   SharpTrader <version>   Sources: <tools / URLs>
Scope: <strategies / sessions / symbols / period>
Status: <one line verdict>
```

## Exchange connectivity audit

| Session | Exchange (confirmed?) | Market | Quotes transport | Orders transport | Available in SharpTrader | Quote freshness | Exec ms p50 / p95 | Reconnects / day | Rejections | Recommendation |
|---|---|---|---|---|---|---|---|---|---|---|

## Symbol mapping validation

| Strategy | Row / pair | Fast or leg-1 symbol (canonical) | Slow or leg-2 symbol (canonical) | Exists (probe) | Quote match | Units / contract | Digits | Min qty / step | Hedge ratio | Verdict | Mismatch and correction |
|---|---|---|---|---|---|---|---|---|---|---|---|

## Liquidity and volatility scan

| Rank | Exchange | Symbol | Type | Data time (UTC) | Spread bps p50 / p90 | Depth 10 bps / 50 bps (USD) | Impact at size (bps) | Max size | ATR % (M1 / H1) | 24 h volume (USD) | Score | Why |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Strategy optimisation (settings)

| Parameter | Current | Proposed | Reason (evidence) | Expected impact | Risk | Confidence | Change rule (any time / stopped) |
|---|---|---|---|---|---|---|---|

Under the table: rollback call, success criterion, test plan (emulator clone / backtest / live), approval request.

## Execution quality

| Session | Strategy | Symbol | Order type | n | Exec ms mean / p50 / p95 / p99 / max | Adverse slippage mean / worst | Fill ratio | Partial | Rejected | Net cost bps |
|---|---|---|---|---|---|---|---|---|---|---|

## Hedge cycles

| Pair | Deals | Unhedged ms p50 / p95 / max | Leg-1 / leg-2 exec ms p50 | Partial | Hanged | Gross capture | Fees (rec./est.) | Funding (est.) | Net | Residual now |
|---|---|---|---|---|---|---|---|---|---|---|

## Risk

| Level | Flag | Where | Evidence | Exposure at stake | Suggested action | Who acts |
|---|---|---|---|---|---|---|

## Performance (daily / weekly / monthly)

| Period (UTC) | Strategy | Session / pair | Trades | Net (SharpTrader) | Est. fees not recorded | Est. funding | Net after estimates | Win % | PF | Max DD | Avg hold | vs previous |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Pre-trading audit

| # | Check | Result | Evidence | Status |
|---|---|---|---|---|

Final: READY / READY WITH WARNINGS / NOT READY / UNKNOWN - MORE DATA REQUIRED, with the reasons, and the line
"This is a technical readiness assessment, not an authorisation to trade."

## Closing section (all reports)

```
Open questions for you: <what only the user can provide>
Not checked: <what could not be checked and why>
Proposed changes needing your approval: <list or "none">
```
