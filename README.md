# SharpTrader crypto arbitrage skills

Ten free skills that teach an AI agent to audit, measure and improve crypto **Latency** and **Hedge** arbitrage in
[SharpTrader](https://bjftradinggroup.com/) through SharpTrader's AI agents server (MCP).

The skills are plain instruction files. They work with Claude, ChatGPT, DeepSeek and any other AI agent that can
connect to an MCP server. They are **read-only by default**: the agent inspects, measures, explains and recommends.
It does not place or close orders, and every setting change needs your approval of that exact change.

![Control Center overview](docs/screenshots/control-center-overview.png)

*The screenshots use example data: an illustrative account, not real results.*

## The ten skills

| Skill | What it does |
|---|---|
| `crypto-exchange-api-auditor` | How each exchange is connected: REST or WebSocket quotes and orders, connection status, quote freshness, execution time, reconnects, rejections. Says whether another connection type would measurably help. |
| `crypto-symbol-mapping-validator` | Every instrument a strategy trades: wrong or missing symbols, USDT against USD, spot against perpetual, contract size and volume units, tick size, minimum quantity. Computes the real hedge ratio of each Hedge pair. |
| `crypto-liquidity-volatility-scanner` | Which instruments are worth arbitraging on your own exchanges: depth at your order size, spread, movement, data quality. Ranks them with the measured figures. |
| `crypto-latency-arbitrage-optimizer` | Latency (OneLeg) strategies: signal frequency, how much of each gap is captured after execution delay, fees, spread and slippage. Proposes small setting changes. |
| `crypto-hedge-arbitrage-optimizer` | Hedge strategies: hedge ratio and exposure, entry and exit thresholds against the cost of four fills and funding, unhedged time, partial and failed hedges. Flags an unmatched leg at once. |
| `crypto-execution-quality-analyzer` | Order latency (median, p95, p99, worst), slippage, fill, partial-fill and rejection ratios per exchange, strategy, symbol and hour. Detects deterioration against a baseline. |
| `crypto-strategy-settings-optimizer` | Reads every setting, relates values to measured results and runs a controlled loop: snapshot, one change, approval, test, before and after, keep or revert. |
| `crypto-arbitrage-risk-guardian` | Balances, open and unexpected positions, net and gross exposure per coin, unmatched hedge legs, drawdown, connectivity, stale data. Raises INFO, WARNING and CRITICAL alerts with evidence. |
| `crypto-arbitrage-performance-analyst` | Net results by strategy, exchange, pair and symbol: gross profit, fees (recorded or estimated), funding, slippage, drawdown. Daily, weekly and monthly reports. |
| `crypto-arbitrage-continuous-review` | Coordinates the others: the 18-check pre-trading audit, daily, weekly and monthly reviews, history of changes, the monitoring plan and the Control Center dashboard. |

## What the skills know

- 31 SharpTrader MCP tools with their arguments.
- 164 Latency (OneLeg) settings and 184 Hedge settings: type, default, whether it can change while the strategy runs,
  its choices, what it does and tuning notes. Settings that have no effect in the current build are marked.
- Which connectors send volume as contracts and which as coins, so a Hedge pair across two exchanges is checked for
  the same exposure on both legs.
- What SharpTrader does not record for crypto: most exchange fees and all funding. The performance skill estimates
  them and labels them as estimates.

The reference files are generated from a SharpTrader build. A check script fails when a tool, argument or setting name
in the skill texts does not exist in SharpTrader.

## Requirements

- SharpTrader with the [AI Agents (MCP) module](https://bjftradinggroup.com/product/sharptrader-ai-agents-mcp/).
  The skills need only the **Read** permission. Applying an approved change also needs the **Settings** permission.
- An AI agent connected to SharpTrader's MCP server.
- Web access for the agent helps: order book depth, contract specifications, fee tiers and funding rates are not
  available over SharpTrader's MCP. Without them the skills ask you, or mark the value UNKNOWN.

## Install

Download from [`dist/`](dist):

- `sharptrader-crypto-arbitrage-plugin.zip`: all ten skills as one plugin.
- one zip per skill. Each zip works on its own and carries the reference files it needs.

**Claude (desktop app or Claude Code).** Add the plugin zip, or unzip the skills into your skills folder.

**ChatGPT and Codex.** Unzip the skills into the skills folder of the ChatGPT desktop app or Codex. Connect
SharpTrader's MCP server as a connector or an MCP server.

**DeepSeek and other models.** Use any MCP client that lets you choose the model. If the client reads Agent Skills
folders, unzip the skills there. If it does not, give the agent the text of `SKILL.md` and the reference files it
names as instructions.

In this repository `skills/` holds the ten `SKILL.md` files and `shared/` holds one copy of the reference files and
assets. The zips in `dist/` are the installable form: there each skill has its own `references/` folder.

## What to ask

```
Run the pre-trading audit for my new ETH hedge.
Are my exchange connections set up well? Should I use WebSocket instead of REST?
Check the symbol mappings and the hedge ratio of every pair.
Which symbols are liquid enough for my order size?
Why does my latency strategy lose after costs?
How long are my hedge legs unhedged?
Which exchange executes worst, and what does it cost me?
Is everything OK? Any unmatched legs?
Give me the weekly performance report, net of estimated fees and funding.
Show me the control center.
```

## Control Center

`crypto-arbitrage-continuous-review` can fill a twelve-tab page, the **Crypto Arbitrage AI Control Center**, with one
snapshot of your data: Overview, Exchanges & APIs, Symbol Mapping, Market Scanner, Latency Arbitrage, Hedge Arbitrage,
Execution Quality, Settings Optimizer, Risk Guardian, Performance Reports, Alerts, Monitoring & Automation. It is a
report of one moment, not a monitoring service. Missing values show as UNKNOWN.

An example with made-up data is in [`control-center/example/`](control-center/example).

| | |
|---|---|
| ![Symbol mapping](docs/screenshots/control-center-mapping.png) | ![Hedge arbitrage](docs/screenshots/control-center-hedge.png) |
| ![Settings optimizer](docs/screenshots/control-center-optimizer.png) | ![Risk guardian](docs/screenshots/control-center-risk.png) |

## Safety

- Read-only by default. No skill places, modifies or closes orders.
- A change needs a snapshot of the current values, one targeted proposal, a written rollback and your explicit
  approval. Approval of one change does not cover the next one.
- The skills never recommend a way around an exchange's permissions, rate limits or trading restrictions.
- An alert, a READY status or a recommendation is information for you, never an authorisation to trade.

## Limits

- The skills have not yet been run by an agent against a live SharpTrader. Names of tools and settings were checked
  against a SharpTrader build.
- Connector volume units were read from the code, not confirmed with orders.
- A check runs when you ask, or when a scheduled task of your agent runs. Polling every minute is not a real
  safeguard for hedge risk: SharpTrader's built-in protections are.
- The independent monitor is a plan only. Nothing is installed.

## Risk

Trading crypto carries a high level of risk. The skills help you check a setup and measure results. They do not
promise profit, and nothing here is financial advice.

## Links

- [MCP for trading: the guide](https://bjftradinggroup.com/mcp-for-trading/)
- [SharpTrader AI Agents (MCP) module](https://bjftradinggroup.com/product/sharptrader-ai-agents-mcp/)
- [Prop firm challenge skills](https://github.com/bjftradinggroup-inc/sharptrader-prop-firm-skills)

© BJF Trading Group Inc.
