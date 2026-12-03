---
name: crypto-arbitrage-continuous-review
description: Runs the ongoing review of SharpTrader crypto arbitrage by coordinating the other crypto-* skills - the full pre-trading audit with a READY / READY WITH WARNINGS / NOT READY / UNKNOWN status, the daily review, weekly optimisation, monthly strategy review and event-driven checks after disconnections, failed orders, slippage, failed hedges, drawdowns or stopped strategies - keeps the history of snapshots, recommendations and changes, proposes the monitoring schedule (and an independent monitor when no scheduler can reach SharpTrader), and builds the interactive "Crypto Arbitrage AI Control Center" dashboard from real data. Use it for a pre-trading or configuration audit, a daily / weekly / monthly review, "what should I look at today", setting up monitoring or automation, or when the user wants the dashboard.
compatibility: Needs SharpTrader's MCP server (Read tools) and the other crypto-* skills. File access (Claude Code, or Claude Desktop with file creation) keeps history between reviews.
---

# Crypto arbitrage continuous review

Read `references/data-rules.md` and `references/safety-and-approval.md` first. This skill orchestrates; the
measurements and verdicts come from the specialised skills:

| Skill | Gives |
|---|---|
| `crypto-exchange-api-auditor` | connection and transport verdicts |
| `crypto-symbol-mapping-validator` | mapping and hedge-ratio verdicts |
| `crypto-liquidity-volatility-scanner` | liquidity safety, instrument ranking |
| `crypto-latency-arbitrage-optimizer` | Latency (OneLeg) analysis and proposals |
| `crypto-hedge-arbitrage-optimizer` | Hedge analysis, unmatched legs, proposals |
| `crypto-execution-quality-analyzer` | execution statistics and deterioration |
| `crypto-strategy-settings-optimizer` | the controlled change loop |
| `crypto-arbitrage-risk-guardian` | exposure, drawdown, alerts |
| `crypto-arbitrage-performance-analyst` | net results, reports |

If a skill is not installed, do its step with its reference files here, or say the step was skipped.

## Workflows

**Initial configuration audit / pre-trading audit** - `references/pre-trading-audit.md`: 18 checks, each with
evidence, then READY / READY WITH WARNINGS / NOT READY / UNKNOWN - MORE DATA REQUIRED, ending with "This is a technical
readiness assessment, not an authorisation to trade." Never start a strategy because of it.

**Daily review** (previous UTC day): net PnL and cycles (performance analyst), execution latency and slippage vs
baseline (execution analyzer), connectivity and reconnects (API auditor), failed orders, unhedged positions and risk
events (risk guardian), deterioration flags. One page, CRITICAL first.

**Weekly optimisation**: compare with previous weeks; settings snapshot diff; candidate settings (settings optimizer)
- at most one proposal per strategy, as a controlled experiment; evaluate running experiments.

**Monthly strategy review**: long-term net and risk-adjusted returns, exchange performance, instrument selection
(scanner), configuration changes and their measured effects, reliability, operating costs; keep / change / retire
proposals per strategy and exchange pair.

**Event-driven checks** - when the user reports, or a scheduled check finds: exchange disconnection, repeated order
failures, significant slippage, failed hedge (hanged deal), major drawdown, unexpected strategy stop, API
authentication or permission errors -> run the risk guardian first, then the specialised skill for the cause.

## History

Keep snapshots, recommendations, approvals, changes and evaluations as `references/history-snapshots.md` describes;
read them at the start of every review so recommendations build on what was tried. Without file access, say so and
hand the snapshot to the user to keep.

## Monitoring and automation

Propose the schedule of `references/monitoring-plan.md` (UTC internally, local time in reports; no weekend pause).
Before calling anything "monitored", check what can actually run it: a chat monitors nothing once closed; a Claude
Code loop only while its session is open; a cloud schedule only if it can reach SharpTrader's MCP endpoint (test one
run). For the 1-minute risk and hedge checks say plainly that polling is not enough on its own and that SharpTrader's
built-in protections are the real safeguard. If no runner fits, give the independent C# Windows Service plan - and
install nothing without the user's approval of the plan, code and steps. Alert thresholds: start from
`assets/monitoring-thresholds.example.json` and let the user set the values (null = the user has not chosen one).

## Dashboard

Build the **SharpTrader — Crypto Arbitrage AI Control Center** from `assets/control-center.html` with a snapshot
of real data (`references/dashboard-data.md`): 12 tabs, filters by exchange, account, strategy and instrument,
charts, data freshness, UNKNOWN / N/A for missing data, approval markers on every proposed change. Never fill it with
sample numbers. It is a report of one moment, not a monitoring service - say so when you hand it over.

## Error handling

- Read tools fail: SharpTrader closed, MCP server off, or token changed - the review cannot run; tell the user.
- A specialised step fails: continue with the others, list the failed step under "Not checked".
- Review over many strategies: summary first (status per strategy), details for the ones with WARNING or worse.

## Examples

- "Run the pre-trading audit for my new ETH hedge" -> 18 checks, final status.
- "Daily review" -> one page from yesterday's data, history updated.
- "Set up monitoring" -> schedule, what can run it here, the plan; nothing installed.
- "Show me the control center" -> collect, fill the snapshot, artifact.

## References

`references/pre-trading-audit.md`, `references/monitoring-plan.md`, `references/history-snapshots.md`,
`references/dashboard-data.md`, `references/report-templates.md`, `references/mcp-tools.md`,
`references/mcp-tool-signatures.md`, `references/data-rules.md`, `references/safety-and-approval.md`;
`assets/control-center.html`, `assets/monitoring-thresholds.example.json`.
