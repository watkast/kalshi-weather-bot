# 15-Minute 1¢ Study

*Updated Mon Dec 28, 1:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6712 finished bets | 1% | $141.55 | +19% | +2.11¢ | $115.30 / $26.25 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6337 | $73.15 | +11% |
| Volatility model ≥ 2%, hold to the close | 12615 | -$108.90 | -7% |
| Momentum model ≥ 2%, hold to the close | 10403 | -$110.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94435 | 94346 | 354 (0%) | 1.07% | -$6,399.60 (-56%) | Hold to the close: -$6,399.60 (-56%) |

*In play or awaiting result: 6. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 55389 | 4.5% | 0.4% (225) | -640% | ❌ Worse |
| Momentum model | 55389 | 4.4% | 0.4% (225) | -664% | ❌ Worse |
| Mean-reversion model | 55389 | 7.9% | 0.4% (225) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55389 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12615 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6712 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3883 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10403 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6337 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4120 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22894 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15984 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10559 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55648 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22138 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94346 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,399.60 | -56% | — |
| Sell at 2¢ | 4068 | 4% | -$9,849.92 | -87% | 47 sec |
| Sell at 3¢ | 2731 | 3% | -$9,842.51 | -87% | 49 sec |
| Sell at 5¢ | 1808 | 2% | -$9,704.40 | -85% | 63 sec |
| Sell at 10¢ | 1070 | 1% | -$9,351.90 | -82% | 66 sec |
| Sell at 25¢ | 580 | 1% | -$8,623.80 | -76% | 80 sec |
| Sell at 50¢ | 369 | 0% | -$7,772.85 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5481 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30997 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22845 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35008 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6213 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6210 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6202 | 27 | 7% | 3% | -44% | -82% | -82% |
| SOL | 6191 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6191 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6189 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6158 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6151 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6143 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3235 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3168 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3101 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2826 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2777 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2752 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2691 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2681 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2671 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2582 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2299 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2159 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1854 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 801 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 779 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 764 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 691 | 4 | 3% | 1% | -46% | -67% | -67% |
| USDMXN | 529 | 1 | 2% | 1% | -82% | -80% | -79% |
| INX | 338 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47657 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46689 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7449 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8414 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13511 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18165 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8047 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22877 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,649 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 1:44:50 PM | 30YRRATE | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:50 PM | AUDUSD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:50 PM | COPPER | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:50 PM | NATGAS | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:50 PM | PLATINUM | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:34 PM | SILVER | DOWN | 25 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:18 PM | EURUSD | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:18 PM | GBPUSD | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:44:18 PM | INX | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:43:54 PM | USDCAD | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:43:54 PM | USDJPY | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:43:38 PM | GOLD | DOWN | 81 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:42:43 PM | BRENT | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:42:43 PM | WTI | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:41:24 PM | NEAR | UP | 3.6 min | -0.473% | 2¢ | ❌ Lost | -$0.15 |
| 12/28 1:41:08 PM | ETH | UP | 3.9 min | -0.223% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:40:52 PM | BTC | UP | 4.1 min | -0.267% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:40:37 PM | XRP | UP | 4.4 min | -0.327% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:40:10 PM | SOL | UP | 4.8 min | -0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:40:10 PM | ZEC | UP | 4.8 min | -0.909% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:39:38 PM | BNB | UP | 5.3 min | -0.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:39:38 PM | DOGE | UP | 5.3 min | -0.390% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:39:38 PM | HYPE | UP | 5.3 min | -0.449% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:29:49 PM | PLATINUM | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:29:49 PM | WTI | DOWN | 11 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:29:33 PM | BRENT | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:29:33 PM | NATGAS | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:29:17 PM | GOLD | UP | 43 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:28:59 PM | BTC | DOWN | 60 sec | +0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:28:59 PM | EURUSD | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
