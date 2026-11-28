# 15-Minute 1¢ Study

*Updated Sat Nov 28, 3:36 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5111 finished bets | 1% | $187.60 | +34% | +3.67¢ | $102.50 / $85.10 |

*Expect about **83 buys a day** (~$12.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4835 | $89.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 9520 | $3.30 | +0% |
| Momentum model ≥ 2%, hold to the close | 7916 | -$55.20 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70130 | 70094 | 260 (0%) | 1.07% | -$4,833.80 (-57%) | Hold to the close: -$4,833.80 (-57%) |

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
| Volatility model | 41530 | 4.6% | 0.4% (168) | -662% | ❌ Worse |
| Momentum model | 41530 | 4.5% | 0.4% (168) | -685% | ❌ Worse |
| Mean-reversion model | 41530 | 7.9% | 0.4% (168) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 41530 | 168 | -47% | -87% | -87% | -85% |
| Volatility model ≥ 2% | 9520 | 81 | +0% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 5111 | 53 | +34% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 2973 | 32 | +60% | -66% | -64% | -61% |
| Momentum model ≥ 2% | 7916 | 60 | -6% | -80% | -79% | -76% |
| Momentum model ≥ 5% | 4835 | 43 | +17% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 3161 | 28 | +29% | -69% | -69% | -65% |
| Mean-reversion model ≥ 2% | 16969 | 113 | -26% | -82% | -82% | -80% |
| Mean-reversion model ≥ 5% | 11822 | 93 | -12% | -80% | -80% | -77% |
| Mean-reversion model ≥ 10% | 7851 | 66 | -4% | -78% | -78% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 41742 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16665 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11687 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70094 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 260 | 0% | -$4,833.80 | -57% | — |
| Sell at 2¢ | 2870 | 4% | -$7,419.60 | -88% | 47 sec |
| Sell at 3¢ | 1927 | 3% | -$7,414.27 | -87% | 48 sec |
| Sell at 5¢ | 1304 | 2% | -$7,290.20 | -86% | 62 sec |
| Sell at 10¢ | 802 | 1% | -$7,003.18 | -83% | 65 sec |
| Sell at 25¢ | 432 | 1% | -$6,469.88 | -76% | 80 sec |
| Sell at 50¢ | 274 | 0% | -$5,868.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3639 | 17 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 22729 | 117 | 7% | 3% | -49% | -86% | -86% |
| 1–2 min | 17410 | 60 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 26303 | 66 | 1% | 0% | -64% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4674 | 22 | 5% | 2% | -37% | -88% | -87% |
| HYPE | 4659 | 16 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4652 | 20 | 4% | 2% | -44% | -86% | -86% |
| BNB | 4647 | 22 | 5% | 2% | -39% | -86% | -85% |
| DOGE | 4644 | 12 | 4% | 2% | -66% | -89% | -89% |
| ETH | 4639 | 19 | 6% | 3% | -48% | -82% | -82% |
| BTC | 4615 | 25 | 5% | 2% | -25% | -86% | -88% |
| NEAR | 4607 | 18 | 5% | 2% | -49% | -85% | -86% |
| XRP | 4605 | 16 | 4% | 2% | -56% | -89% | -88% |
| GOLD | 2456 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2451 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2406 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2173 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2134 | 7 | 3% | 1% | -69% | -91% | -90% |
| GBPUSD | 2078 | 8 | 2% | 1% | -64% | -96% | -95% |
| COPPER | 2061 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2028 | 6 | 2% | 1% | -72% | -97% | -96% |
| NATGAS | 2023 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1963 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1604 | 7 | 2% | 1% | -59% | -90% | -90% |
| USDCAD | 1504 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1132 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 70 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 35673 | 135 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34421 | 125 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6057 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6650 | 26 | 3% | 1% | -37% | -91% | -91% |
| 0.1–0.2% | 10354 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13143 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5523 | 24 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16784 | 51 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16652 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17169 | 75 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 19489 | 52 | 4% | 2% | -69% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,134 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/28 3:29:07 PM | BTC | DOWN | 53 sec | +0.062% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:27:16 PM | HYPE | DOWN | 2.7 min | +0.387% | 0¢ | ❌ Lost | $0.00 |
| 11/28 3:27:00 PM | XRP | DOWN | 3.0 min | +0.139% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:27:00 PM | ETH | DOWN | 3.0 min | +0.135% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:26:44 PM | DOGE | DOWN | 3.2 min | +0.225% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:26:44 PM | ZEC | DOWN | 3.2 min | +0.401% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:26:28 PM | NEAR | DOWN | 3.5 min | +0.351% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:25:44 PM | SOL | DOWN | 4.3 min | +0.214% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:25:28 PM | BNB | DOWN | 4.5 min | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:14:41 PM | BNB | UP | 19 sec | -0.062% | 0¢ | ❌ Lost | $0.00 |
| 11/28 3:14:41 PM | BTC | DOWN | 19 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 11/28 3:14:41 PM | HYPE | DOWN | 19 sec | -0.008% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 3:14:41 PM | SOL | DOWN | 19 sec | +0.010% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 3:14:21 PM | ZEC | UP | 38 sec | -0.142% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 3:14:21 PM | NEAR | DOWN | 38 sec | +0.041% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 3:13:49 PM | ETH | UP | 70 sec | -0.085% | 3¢ | ❌ Lost | -$0.15 |
| 11/28 3:13:33 PM | DOGE | DOWN | 87 sec | +0.149% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 3:13:14 PM | XRP | DOWN | 1.8 min | +0.085% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:58:34 PM | NEAR | DOWN | 85 sec | +0.061% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 2:58:34 PM | ZEC | DOWN | 85 sec | +0.147% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:58:15 PM | HYPE | DOWN | 1.8 min | +0.057% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 2:56:36 PM | BTC | DOWN | 3.4 min | +0.148% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:56:20 PM | XRP | DOWN | 3.6 min | +0.182% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:56:02 PM | BNB | DOWN | 4.0 min | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:55:46 PM | SOL | DOWN | 4.2 min | +0.168% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:54:23 PM | DOGE | DOWN | 5.6 min | +0.295% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:54:06 PM | ETH | DOWN | 5.9 min | +0.227% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:44:54 PM | NEAR | DOWN | 6 sec | -0.048% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 2:44:02 PM | HYPE | UP | 58 sec | -0.117% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 2:43:46 PM | ZEC | UP | 74 sec | -0.184% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
