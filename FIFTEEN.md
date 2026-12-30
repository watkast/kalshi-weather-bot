# 15-Minute 1¢ Study

*Updated Wed Dec 30, 11:47 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6817 finished bets | 1% | $145.50 | +20% | +2.13¢ | $109.45 / $36.05 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6433 | $64.00 | +9% |
| Momentum model ≥ 2%, hold to the close | 10574 | -$114.95 | -10% |
| Volatility model ≥ 2%, hold to the close | 12838 | -$120.70 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97048 | 96959 | 367 (0%) | 1.07% | -$6,533.65 (-56%) | Hold to the close: -$6,533.65 (-56%) |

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
| Volatility model | 56559 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56559 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56559 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56559 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12838 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6817 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3949 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10574 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6433 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4179 | 35 | +22% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23361 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16322 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10769 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56818 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22904 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17237 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96959 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,533.65 | -56% | — |
| Sell at 2¢ | 4204 | 4% | -$10,130.61 | -87% | 47 sec |
| Sell at 3¢ | 2822 | 3% | -$10,109.07 | -87% | 49 sec |
| Sell at 5¢ | 1870 | 2% | -$9,938.15 | -85% | 63 sec |
| Sell at 10¢ | 1104 | 1% | -$9,539.41 | -82% | 66 sec |
| Sell at 25¢ | 599 | 1% | -$8,792.96 | -75% | 81 sec |
| Sell at 50¢ | 380 | 0% | -$7,916.65 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5741 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 31899 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23369 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35934 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6344 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6338 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6334 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6324 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6321 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6317 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6285 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6281 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6274 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3331 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3266 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3204 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2934 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2867 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2840 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2784 | 12 | 3% | 1% | -60% | -78% | -78% |
| USDJPY | 2764 | 9 | 2% | 1% | -70% | -92% | -92% |
| COPPER | 2763 | 7 | 2% | 1% | -76% | -83% | -83% |
| PALLADIUM | 2675 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2399 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2258 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1947 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 836 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 802 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 799 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 716 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 596 | 2 | 2% | 1% | -69% | -81% | -81% |
| INX | 360 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49046 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47913 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7580 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8575 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13800 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18618 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8183 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22677 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,597 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 11:44:52 AM | 10YRRATE | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:52 AM | COPPER | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:36 AM | 30YRRATE | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:36 AM | 5YRRATE | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:36 AM | BTC | DOWN | 24 sec | +0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/30 11:44:36 AM | USDJPY | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:36 AM | WTI | UP | 24 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:19 AM | USDMXN | UP | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:44:05 AM | HYPE | DOWN | 55 sec | +0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/30 11:44:05 AM | NATGAS | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:43:46 AM | BNB | DOWN | 73 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/30 11:43:30 AM | PALLADIUM | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:58 AM | ETH | DOWN | 2.0 min | +0.132% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:58 AM | GOLD | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:34 AM | NEAR | DOWN | 2.4 min | +0.436% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:34 AM | SOL | DOWN | 2.4 min | +0.268% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:18 AM | DOGE | DOWN | 2.7 min | +0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:18 AM | PLATINUM | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:42:18 AM | SILVER | DOWN | 2.7 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 11:41:47 AM | ZEC | DOWN | 3.2 min | +0.547% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:40:20 AM | XRP | DOWN | 4.7 min | +0.229% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:29:29 AM | 30YRRATE | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:57 AM | AUDUSD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:57 AM | GOLD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:03 AM | SILVER | DOWN | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:03 AM | USDJPY | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:27:47 AM | PLATINUM | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:27:27 AM | PALLADIUM | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:27:11 AM | INX | DOWN | 2.8 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/30 11:26:39 AM | COPPER | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
