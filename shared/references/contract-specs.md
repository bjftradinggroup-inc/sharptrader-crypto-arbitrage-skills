# Contract specification checks and hedge ratios

SharpTrader's MCP does not expose contract specifications. Collect them per symbol and venue, with their source and
date, before any mapping, sizing or hedge-ratio verdict. Missing a critical field = verdict UNKNOWN, and no live
recommendation that depends on it.

## The fields, and why each matters

| Field | Why | Critical for |
|---|---|---|
| Base asset, quote asset | BTCUSDT and BTCUSD are different prices (USDT/USD basis) | mapping, offsets |
| Market type: spot, margin, perpetual, dated future | perpetuals carry funding; futures expire; spot needs inventory | hedging, risk |
| Linear (USDT/USDC-margined) or inverse (coin-margined) | inverse PnL and exposure are in coin, not USD | hedge ratio, PnL |
| Contract size / multiplier (contract value) | 1 contract may be 0.001 BTC, 0.01 BTC, 1 BTC, or 100 USD | volume units, hedge ratio |
| Tick size, price precision | Digits and point-based settings depend on it | Latency `Digits`, all point settings |
| Quantity step, min quantity, min notional | orders below or between steps are rejected or rounded | `Lots`, `Lots1/2`, random lots |
| Max order size, position limits | large orders rejected or split | sizing |
| Margin and settlement currency | which balance is consumed; currency of PnL | risk, PnL conversion |
| Funding interval and mechanism (perpetuals) | a recurring cost or income of holding | Hedge economics |
| Fee currency, maker/taker rates for the user's tier | cost per fill | thresholds, net PnL |
| Trading permissions of the API key and account | spot only, futures disabled, reduce-only, region limits | everything |

**Sources, in order:** the exchange's public instrument endpoint (e.g. the exchange's "exchange info" / "instruments"
API), the exchange's official documentation, what the user reads in SharpTrader's session properties for the symbol. Write down which one you used.
Never fill a field from general knowledge without saying so.

## Points and digits

SharpTrader's point = 10^-Digits of the price. A Latency row's distances in `DiffUnits` = Points are multiples of that
point; with `Digits` wrong by one, every point distance is wrong by a factor of 10. Check: price x 10^Digits should be
the price written without its decimal point, at the symbol's tick precision. In Percent units the distances do not
depend on Digits (safer when one setting covers symbols at very different prices).

## Exposure of one order, in base coin

| Instrument | Exposure of volume V (in the connector's units, `exchange-connectors.md`) |
|---|---|
| Spot, or a linear contract whose volume is in base coin | V coins |
| Linear contract whose volume is in contracts, contract value c coins | V x c coins |
| Inverse contract, volume in contracts of face value F (in USD) at price P | V x F / P coins (changes with price) |

USD value = coins x price (in the quote currency; convert USDT/USDC to USD at the observed rate if the report is in USD).

## Hedge ratio for a Hedge pair

Goal: the two legs hold the same exposure in base coin at the time of opening, in opposite directions.

```
coins1 = exposure(Lots1 on leg 1)       coins2 = exposure(Lots2 on leg 2)
ratio error = |coins1 - coins2| / max(coins1, coins2)
```

- ratio error <= 1 step of the coarser leg's quantity step: **VALID**.
- above that but below 5 %: **WARNING** - the residual is a small directional position; say how large in USD.
- 5 % or more, or legs in the same direction: **INVALID** - the pair is not a hedge.
- any input UNKNOWN (contract size, units of a connector): **UNKNOWN**.

Examples (illustrative numbers; verify the real contract values):
- Binance USDT-M BTCUSDT (base coin) vs OKX BTC-USDT-SWAP with contract value 0.01 BTC (contracts): for 0.05 BTC,
  `Lots1 = 0.05`, `Lots2 = 0.05 / 0.01 = 5`.
- Linear vs inverse: an inverse leg's coin exposure moves with price, so a fixed `Lots2` is only a hedge at one price;
  the residual grows as the price moves (re-check at today's price; say so).
- Spot vs perpetual: same coins, but the spot leg needs inventory and the perpetual pays or receives funding.

Round both legs to their quantity steps **before** comparing: a ratio that rounds differently on each venue is a
recurring residual.

## Quote currency and conversion

- BTCUSDT vs BTCUSD (or vs BTCUSDC): the legs differ by the USDT/USD rate (often a few basis points, sometimes more).
  A Hedge pair needs an `Offset` (or `RecalcOffsets`); a Latency row needs offsets (`SlowBidOffset` /
  `SlowAskOffset` or `OffsetCalc`), or the strategy trades the stablecoin basis instead of the latency gap.
- In Percent units a USDT/USD basis of x % shifts every difference by x %: compare it with `DiffToOpen`.
- Coin-quoted pairs (ETHBTC) vs fiat-quoted pairs are not the same instrument: INVALID unless the strategy is built for a cross.

## Perpetuals vs dated futures vs spot

- Perpetual premium (basis to spot) moves with funding: a fixed offset drifts. Prefer automatic offsets, and include
  funding in the cost of holding (`hedge-optimization.md`).
- Dated futures converge to spot at expiry: a basis trade has a known horizon; mapping must change at roll.
- Product differences are not errors when they are intended (cash-and-carry), but they are never a "latency gap":
  the skill must say which difference the strategy is actually trading.
