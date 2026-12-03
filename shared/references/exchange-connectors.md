# Crypto exchange connections in SharpTrader

What SharpTrader can connect to, per exchange and market, and by which transport. This is the list of SharpTrader's
session window (Session properties -> quotes type / trade type -> exchange). A session's `quoteConnection` and
`tradeConnection` (`list_sessions`) say which transport it uses now; the exchange is in the session's name and must be
confirmed by the user (`mcp-tools.md`). If an exchange below is missing from the user's session window, their
SharpTrader build does not include it.

Columns: **REST** = `CRYPTO_REST` (quotes by polling and orders over REST, one connector for both); **WS quotes** =
`CRYPTO_WS` (push market data); **WS orders** = `CRYPTO_WEBSOCKET` (orders over the exchange's WebSocket trading API).
A session may combine any quotes type with any trade type, e.g. WS quotes + REST orders.

| Exchange / market | REST | WS quotes | WS orders |
|---|---|---|---|
| Binance spot | `BINANCE` | `WS_BINANCE` | - |
| Binance USDT-M futures | `BINANCE_USDT_FUTURES` | `WS_BINANCE_USDT_FUTURES` | `BINANCE_USDT_FUTURES` |
| Binance TR | `BINANCE_TR` | `WS_BINANCE_TR` | - |
| Bitbank | `BITBANK` | `WS_BITBANK` | - |
| Bitfinex | `BITFINEX_V1`, `BITFINEX_V2` | `WS_BITFINEX` | `BITFINEX_USDT_FUTURES` |
| bitFlyer | `BITFLYER` | `WS_BITFLYER` | - |
| Bitget USDT-M futures | - | `WS_BITGET_USDT_FUTURES` | `BITGET_USDT_FUTURES` |
| BitMEX | `BITMEX` | `WS_BITMEX` | - |
| Bitstamp | `BITSTAMP` | `WS_BITSTAMP` | - |
| BtcTurk | `BTCTURK` | `WS_BTCTURK` | - |
| Bybit | `BYBIT` | `WS_BYBIT` | - |
| Bybit USDT perpetual | `BYBIT_USDT_PERPERTUAL` | `WS_BYBIT_USDT_PERPETUAL` | `BYBIT_USDT_FUTURES` |
| Coinbase | `GDAX` (Coinbase's former API name) | `WS_COINBASE` | `COINBASE` |
| CEX.IO | `CEX_IO` | `WS_CEX_IO` | `CEX_IO` |
| Coinmetro | `COINMETRO` | `WS_COINMETRO` | - |
| Crypto.com | `CRYPTO_COM` | `WS_CRYPTO_COM` | `CRYPTO_COM` |
| Deribit | `DERIBIT` | `WS_DERIBIT` | `DERIBIT_FUTURES` |
| EXMO | `EXMO` | - | - |
| Free2Ex | - | `WS_FREE2EX` | `FREE2EX` |
| Gate.io USDT futures | `GATE_IO_FUTURES` | `WS_GATE_IO_FUTURES` | - |
| Gate TradFi | - | `WS_GATE_TRADFI` | `GATE_TRADEFI` |
| GMO Coin | `GMOCOIN` | `WS_GMOCOIN` | - |
| HitBTC | `HITBTC` | `WS_HITBTC` | `HITBTC_USDT_FUTURES` |
| HTX (Huobi) spot | `HTX`, `HUOBI` | `WS_HTX_SPOT`, `WS_HUOBI` | `HTX_SPOT` |
| HTX coin-margined swaps | `HTX_SWAP`, `HUOBI_SWAP` | `WS_HUOBI_SWAP` | - |
| HTX USDT-margined swaps | `HTX_USDT_SWAP`, `HUOBI_USDT_SWAP` | `WS_HTX_USDT_SWAP`, `WS_HUOBI_USDT_SWAP` | `HTX_USDT_FUTURES` |
| Independent Reserve | `INDEPENDENTRESERVE` | `WS_INDEPENDENT_RESERVE` | - |
| Kraken spot | `KRAKEN` | `WS_KRAKEN` | `KRAKEN_SPOT` |
| Kraken futures | `KRAKEN_FUTURES` | `WS_KRAKEN_FUTURES` | - |
| KuCoin futures | `KUKOIN_FUTURES` | `WS_KUKOIN_FUTURES` | - |
| MEXC spot | `MEXC` | `WS_MEXC` | - |
| MEXC USDT-M futures | `MEXC_FUTURES` (orders only: it gives no quotes, use `WS_MEXC_FUTURES`) | `WS_MEXC_FUTURES` | - |
| Nexo | `NEXO` | `WS_NEXO` | - |
| OKX | `OKEX_V5` | `WS_OKEX_V5` | `OKX_USDT_SWAP` |
| Poloniex spot | `POLONIEX` | `WS_POLONIEX` | - |
| Poloniex futures | `POLONIEX_FUTURES` | `WS_POLONIEX_FUTURES` | - |
| SFOX | `SFOX` | `WS_SFOX` | - |

Also in the lists: FTX and Bittrex connectors (both exchanges have stopped operating - flag any session still using
them), BTC-Alpha, Trade Satoshi, YoBit (REST only), Tradovate (a futures broker, not crypto) and Global Data Feeds
(data only). FIX: a venue that offers FIX connects as a generic `FIX` session; whether a given crypto venue's FIX works
with SharpTrader is UNKNOWN until the user has tried it.

## Transport: what to recommend, and what not to claim

- **Quotes over REST polling (`CRYPTO_REST` as quotes)** are as old as the polling interval plus the request's round
  trip; every poll also spends request weight against the rate limit. If the exchange has a `WS quotes` entry above,
  a WebSocket quotes connection is the supported alternative: push updates, no polling budget. Recommend it **when the
  measurements show stale or slow quotes** (see the audit in `crypto-exchange-api-auditor`), not by default.
- **Order transport is a separate question.** WebSocket order entry avoids a new HTTPS request per order and can be
  faster, but only where a `WS orders` entry exists, and the gain must show in `executionMsOpen` / `executionMsClose`
  before and after. Never claim WebSocket order entry is always faster, and never assume it exists because WebSocket
  quotes do.
- **The fast feed of the Latency strategy** should be the fastest, most liquid reference available; the slow session is
  the venue being traded. A REST-polled fast feed defeats the purpose of the strategy.
- **Order states over REST** are polled at the connection's refresh interval: a fill can be known late, which shows
  as long `executionMsOpen` / `executionMsClose` values and delays the second leg of a Hedge deal.
- Exchange API features (FIX availability, institutional endpoints, colocation) depend on the account type: ask the
  user, and check the exchange's official API documentation before recommending one. Do not state rate limits or
  endpoint availability from memory: they change; cite the page and its date.

## Volume units: what `Lots` means on each connector

SharpTrader sends the strategy's volume to the exchange. Whether that number is coins or contracts depends on the
connector (checked in SharpTrader's connector code, December 2026):

| Connector | Volume sent as |
|---|---|
| MEXC futures (`MEXC_FUTURES`) | base coin; SharpTrader converts to contracts (contract size, rounded to the volume unit) |
| Gate.io USDT futures (`GATE_IO_FUTURES`) | base coin; converted to contracts |
| HTX / Huobi swaps (REST and `HTX_USDT_FUTURES`) | sent as is: **contracts** |
| OKX USDT swaps over WebSocket orders (`OKX_USDT_SWAP`) | sent as is (`sz`): **contracts** (an OKX swap contract is a fraction of a coin, e.g. 0.01 BTC for BTC-USDT-SWAP - check the contract value) |
| Binance USDT-M futures | sent as is (`quantity`): base coin |
| Bybit USDT perpetual | sent as is (`qty`): base coin |
| Bitget USDT-M futures | sent as is (`size`): base coin |
| Spot connectors | base coin (amount of the coin bought or sold) |
| any other | UNKNOWN: confirm with the exchange's API documentation of the order quantity field, or one minimum-size test order placed by the user |

Consequences:

- Two legs of a Hedge pair on connectors with different units need `Lots1` and `Lots2` in different numbers for the
  same exposure (`contract-specs.md`).
- A spot leg needs the coin (to sell) or the quote currency (to buy) in the account; a sell on spot without holding
  the coin is rejected ("balance" / "funds" rejections block a Hedge pair until it is unblocked by hand).
- `Leverage` / `LeverageOpen1/2` are sent where the connector supports leverage on the order (futures). On spot they
  have no meaning.
