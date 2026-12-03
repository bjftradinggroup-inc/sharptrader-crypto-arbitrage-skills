# Control Center dashboard: how to fill it

`assets/control-center.html` is the **SharpTrader — Crypto Arbitrage AI Control Center**: twelve tabs (Overview,
Exchanges & APIs, Symbol Mapping, Market Scanner, Latency Arbitrage, Hedge Arbitrage, Execution Quality, Settings
Optimizer, Risk Guardian, Performance Reports, Alerts, Monitoring & Automation), filters by exchange, account,
strategy and instrument, charts with hover values, light/dark. It shows **one snapshot** you collected; it does not
fetch anything and does not monitor anything.

## Making the artifact

1. Collect the data with the skills' read-only workflows. Every value must come from this conversation's tool calls,
   public data you fetched, or the user. Leave out (or set `null`) what you do not have: the page shows UNKNOWN.
2. Copy the template **unchanged** and replace only the JSON inside `<script type="application/json" id="snapshot">`.
   Escape `</` as `<\/` inside strings. With file tools, copy the file and replace the block; without them, write
   the whole page as an artifact, keeping the template's code as it is.
3. Show it as an HTML artifact (Claude: an artifact of type HTML; other agents: an HTML file the user opens).
4. Say in your message the data time, what is UNKNOWN and why, and that proposed changes need approval.

Never put sample or made-up numbers in a dashboard for the user. Numbers from a test or an emulator clone are labelled
so in `meta.note` and in the row (`strategy` label of the clone).

## Snapshot schema

All keys optional; times as ISO 8601 UTC strings (`2026-12-03T09:00:00Z`); numbers as numbers (not strings);
`null` = unknown. Rows are filtered by the dashboard filters through the fields `exchange`, `session` / `account` /
`session1` / `session2`, `strategy` / `label`, `symbol` / `instrument` / `symbolA` / `symbolB`.

```json
{
  "meta": { "generatedUtc": "…Z", "sharptraderVersion": "from get_overview", "timeZone": "from get_overview",
            "sources": ["list_sessions", "get_order_history 2026-11-26..2026-12-03", "public: <exchange> depth API"],
            "note": "anything the reader must know first" },
  "overview": { "status": "READY | READY WITH WARNINGS | NOT READY | UNKNOWN - MORE DATA REQUIRED", "statusReason": "…",
                "netPnlToday": 0, "currency": "USDT" },
  "sessions": [ { "session": "name", "exchange": "…", "exchangeConfirmed": true, "market": "spot | perpetual | futures",
                  "quoteConnection": "CRYPTO_WS", "tradeConnection": "CRYPTO_REST", "quoteStatus": "CONNECTED", "tradeStatus": "CONNECTED",
                  "ping": "text", "lastTick": "…Z", "execMsP50": 0, "execMsP95": 0, "reconnectsPerDay": 0, "rejections": 0,
                  "rateLimit": null, "recommendation": "…" } ],
  "strategies": [ { "label": "…", "type": "OneLeg | Hedge", "status": "Running | Stopped", "tradingEnabled": true,
                    "openOrders": 0, "pnl": 0, "errors": 0 } ],
  "mappings": [ { "strategy": "…", "row": "index or pair", "symbolA": "canonical", "symbolB": "canonical", "exists": true,
                  "units": "…", "ratio": "…", "verdict": "VALID | WARNING | INVALID | UNKNOWN", "mismatch": "…", "correction": "…" } ],
  "scanner": [ { "rank": 1, "exchange": "…", "symbol": "…", "type": "…", "dataTime": "…Z", "spreadBpsP50": 0, "spreadBpsP90": 0,
                 "depth10Usd": 0, "depth50Usd": 0, "impactBps": 0, "maxSize": 0, "atrPctM1": 0, "volume24hUsd": 0, "score": 0, "why": "…" } ],
  "latency": { "strategies": [ { "label": "…", "session": "slow session", "signals": 0, "trades": 0, "captureRatio": 0,
                                 "edgeBps": 0, "costBps": 0, "netPerTrade": 0, "execMsP95": 0, "finding": "…" } ],
               "settings": [ { "strategy": "…", "instrument": "…", "name": "DiffToOpen", "value": 0, "note": "…" } ] },
  "hedge": { "pairs": [ { "strategy": "…", "pair": "…", "session1": "…", "session2": "…", "ratioVerdict": "VALID", "deals": 0,
                          "unhedgedMsP50": 0, "unhedgedMsP95": 0, "hanged": 0, "net": 0, "residualCoins": 0, "residualStatus": "Good | Critical" } ] },
  "execution": [ { "session": "…", "strategy": "…", "symbol": "…", "orderType": "MARKET", "n": 0, "execMsP50": 0, "execMsP95": 0,
                   "execMsP99": 0, "execMsMax": 0, "adverseSlipMean": 0, "adverseSlipWorst": 0, "fillRatio": 0, "partialRatio": 0,
                   "rejectRatio": 0, "netCostBps": 0 } ],
  "optimizer": { "proposals": [ { "id": "R1", "strategy": "…", "parameter": "…", "current": 0, "proposed": 0, "reason": "…",
                                  "expectedImpact": "…", "risk": "…", "confidence": "low | medium | high",
                                  "status": "proposed | approved | applied | reverted | kept", "approvalRequired": true } ],
                 "experiments": [ { "id": "R1", "strategy": "…", "change": "…", "before": "…", "after": "…", "sample": "…", "verdict": "keep | revert | inconclusive" } ] },
  "risk": { "exposures": [ { "session": "…", "coin": "BTC", "netCoins": 0, "netUsd": 0, "grossUsd": 0 } ],
            "drawdown": { "current": 0, "max": 0, "currency": "USDT" }, "margin": null,
            "flags": [ { "level": "INFO | WARNING | CRITICAL", "flag": "…", "where": "…", "evidence": "…", "exposureUsd": 0, "action": "…", "who": "user | SharpTrader" } ] },
  "performance": { "currency": "USDT",
                   "daily": [ { "date": "2026-12-02", "strategy": "…", "session": "…", "trades": 0, "net": 0, "estFees": 0, "estFunding": 0, "netAfterEstimates": 0 } ],
                   "weekly": [ { "period": "2026-W49", "strategy": "…", "trades": 0, "net": 0, "profitFactor": 0, "maxDrawdown": 0, "vsPrevious": "…" } ],
                   "monthly": [ { "period": "2026-11", "strategy": "…", "trades": 0, "net": 0, "profitFactor": 0, "maxDrawdown": 0, "vsPrevious": "…" } ] },
  "alerts": [ { "time": "…Z", "level": "CRITICAL", "message": "…", "where": "…", "evidence": "…", "status": "open | resolved" } ],
  "monitoring": [ { "task": "…", "frequency": "…", "runner": "chat | Claude Code loop | cloud schedule | Windows service | not set up",
                    "lastRun": "…Z", "nextRun": "…Z", "status": "OK | WARNING | UNKNOWN" } ]
}
```

Status words show with an icon (✓ good, ! warning, × critical, ? unknown): use `VALID`, `WARNING`, `INVALID`,
`CRITICAL`, `CONNECTED`, `DISCONNECTED`, `READY`, `NOT READY`, `UNKNOWN…` as written.
