# Symbol normalization and how SharpTrader resolves symbols

## A canonical key per instrument

Write every symbol as `BASE/QUOTE:TYPE[:EXPIRY]` before comparing venues:

| Venue spelling | Canonical |
|---|---|
| `BTCUSDT` (Binance spot) | `BTC/USDT:SPOT` |
| `BTCUSDT` (Binance USDT-M futures session) | `BTC/USDT:PERP` |
| `BTC-USDT` (OKX spot) | `BTC/USDT:SPOT` |
| `BTC-USDT-SWAP` (OKX) | `BTC/USDT:PERP` |
| `BTC_USDT` (Gate, MEXC futures) | `BTC/USDT:PERP` on a futures session |
| `XBTUSD` (BitMEX), `XBT/USD` (Kraken) | `BTC/USD:...` - XBT is BTC |
| `BTC-PERPETUAL` (Deribit) | `BTC/USD:PERP:INVERSE` (check: Deribit has inverse and linear contracts) |
| `tBTCUSD` (Bitfinex) | `BTC/USD:SPOT` |
| `BTCUSD_PERP`, `BTCUSD_251226` | coin-margined perpetual / dated future |

Rules:
1. The **session** decides the market type, not the spelling: the same `BTCUSDT` is spot on a spot session and a
   perpetual on a futures session. Take the type from the session's connector (`exchange-connectors.md`).
2. Separators (`-`, `_`, `/`, none) and case carry no meaning; prefixes like `t` (Bitfinex) do not either.
3. Aliases: XBT = BTC. Others (e.g. a venue's own ticker for a renamed coin) need the venue's instrument list - do not
   assume two tickers are the same coin because they look alike.
4. Quote currencies are **not** interchangeable: USD, USDT, USDC, FDUSD, EUR are different quotes (`contract-specs.md`).
5. Multiplier prefixes (`1000PEPEUSDT`, `1000SHIB`) mean 1 unit = 1000 coins: price and quantity are scaled.

## How the Latency strategy picks its traded symbol

For each instrument row, `Name` is the **fast feed's** symbol. The traded (slow) symbol is:

1. the line `Name=SLOW` of the strategy's `Mapping` (lines separated by `;` or new lines; the left side is compared
   with `Name` without `/`), else
2. `Name` without `/`, plus the strategy's `suffix` (some setups insert a `/` for six-letter names).

`Mapping` and `suffix` are read-only over MCP (`get_strategy_settings`); the user edits them in the strategy window.

Checks per row:
- the fast symbol exists in the fast session, and the resolved slow symbol exists in the slow session (probe with
  `get_indicator_values`, `mcp-tools.md`);
- both canonical keys have the same base asset; the same quote, or an offset that covers the quote difference;
- `Digits` matches the slow symbol's price precision (`contract-specs.md`);
- `Lots` respects the slow symbol's minimum quantity and step in the slow connector's units.

## How the Hedge strategy picks its symbols

`SymbolNameOn1` is leg 1's symbol as session 1 names it; `SymbolNameOn2` is leg 2's as session 2 names it. No mapping
is applied. Checks: both exist (probe), same base asset, compatible quotes or an `Offset`, and the hedge ratio of
`Lots1` / `Lots2` (`contract-specs.md`).

## Reversed or crossed mappings

- A row whose fast symbol is `ETHBTC` and slow symbol `BTCETH`-like inverted quotes: prices are reciprocals - INVALID.
- A Latency row whose `Name` resolves to a different coin through a stale `Mapping` line (e.g. a copied line from
  another strategy) - INVALID; show the line.
- Two rows that resolve to the same slow symbol with the same `Comment` - their orders cannot be told apart.
- Direction: in a Hedge pair, `CurrDiff1` sells leg 1 and buys leg 2. If the user's intent was the opposite (e.g. spot
  leg can only sell what it holds), check `AllowBuy1/AllowSell1/AllowBuy2/AllowSell2`.

## Probing a symbol

```
get_indicator_values  session=<session>  symbol=<symbol>  timeframe=M1  indicator=SMA  count=1
```
- `Session 'X' has no symbol 'Y'` -> the symbol is not in the session: INVALID mapping (or a spelling issue: try the
  venue's own spelling, then ask the user).
- values, or a warning such as "no candles" / "candle collection off" -> the symbol exists in the session.
- the quotes connection down -> a warning says so; existence is still shown.
