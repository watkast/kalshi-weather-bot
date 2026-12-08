# 15-Minute 1¢ Study

*Updated Tue Dec 8, 12:06 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5454 finished bets | 1% | $207.90 | +35% | +3.81¢ | $82.40 / $125.50 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5205 | $92.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 10268 | -$16.25 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5454 | -$51.35 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76418 | 76367 | 274 (0%) | 1.07% | -$5,391.70 (-58%) | Hold to the close: -$5,391.70 (-58%) |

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
| Volatility model | 45098 | 4.5% | 0.4% (178) | -656% | ❌ Worse |
| Momentum model | 45098 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 45098 | 7.9% | 0.4% (178) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45098 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10268 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5454 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3147 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8553 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5205 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3376 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18498 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12860 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8496 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45310 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18108 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12949 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76367 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,391.70 | -58% | — |
| Sell at 2¢ | 3177 | 4% | -$8,079.68 | -88% | 47 sec |
| Sell at 3¢ | 2126 | 3% | -$8,076.56 | -88% | 49 sec |
| Sell at 5¢ | 1423 | 2% | -$7,952.75 | -86% | 63 sec |
| Sell at 10¢ | 859 | 1% | -$7,668.41 | -83% | 65 sec |
| Sell at 25¢ | 464 | 1% | -$7,089.86 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,438.45 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4130 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24854 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18880 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28490 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5069 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5056 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5049 | 20 | 4% | 2% | -48% | -87% | -86% |
| DOGE | 5045 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5040 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5034 | 20 | 7% | 3% | -50% | -82% | -82% |
| BTC | 5008 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5006 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 5003 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2655 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2645 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2590 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2355 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2311 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2257 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2225 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2207 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2193 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2133 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1798 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1685 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1312 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 615 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 588 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 565 | 2 | 4% | 2% | -67% | -94% | -95% |
| 2YRRATE | 561 | 4 | 4% | 2% | -33% | -61% | -60% |
| INX | 194 | 1 | 3% | 1% | -52% | -95% | -96% |
| USDMXN | 168 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38810 | 142 | 4% | 2% | -58% | -88% | -88% |
| DOWN (bought NO) | 37557 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6308 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6966 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10919 | 37 | 4% | 2% | -55% | -89% | -89% |
| 0.2–0.5% | 14370 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6732 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18405 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 11:59:48 AM | BTC | DOWN | 12 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:59:32 AM | ZEC | DOWN | 28 sec | +0.174% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:59:32 AM | GBPUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:59:32 AM | HYPE | UP | 28 sec | -0.061% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:59:32 AM | ETH | DOWN | 28 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:59:16 AM | BNB | UP | 44 sec | -0.112% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:58:42 AM | COPPER | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:26 AM | SILVER | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:10 AM | USDCAD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:10 AM | DOGE | UP | 1.8 min | -0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:10 AM | XRP | UP | 1.8 min | -0.287% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:57:54 AM | NEAR | UP | 2.1 min | -0.569% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:57:18 AM | USDMXN | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:54:46 AM | SOL | UP | 5.2 min | -0.644% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:53:53 AM | AUDUSD | DOWN | 6.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:51 AM | AUDUSD | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:32 AM | ZEC | DOWN | 27 sec | +0.326% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:32 AM | NEAR | UP | 27 sec | -0.060% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:44:32 AM | INX | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:32 AM | 30YRRATE | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:16 AM | GBPUSD | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:16 AM | EURUSD | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:00 AM | DOGE | DOWN | 59 sec | +0.061% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:44:00 AM | BTC | DOWN | 59 sec | +0.232% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:43:08 AM | GOLD | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:42:36 AM | SOL | DOWN | 2.4 min | +0.323% | 4¢ | ❌ Lost | -$0.15 |
| 12/8 11:42:36 AM | BNB | DOWN | 2.4 min | +0.150% | 18¢ | ❌ Lost | -$0.15 |
| 12/8 11:42:36 AM | ETH | DOWN | 2.4 min | +0.239% | 4¢ | ❌ Lost | -$0.15 |
| 12/8 11:42:17 AM | XRP | DOWN | 2.7 min | +0.351% | 2¢ | ❌ Lost | -$0.15 |
| 12/8 11:42:01 AM | BRENT | DOWN | 3.0 min | — | 4¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
