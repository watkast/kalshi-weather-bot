# 15-Minute 1¢ Study

*Updated Fri Dec 25, 9:16 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6436 finished bets | 1% | $172.60 | +25% | +2.68¢ | $88.90 / $83.70 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6104 | $97.75 | +15% |
| Volatility model ≥ 2%, hold to the close | 12149 | -$53.55 | -4% |
| Momentum model ≥ 2%, hold to the close | 10035 | -$96.20 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91772 | 91683 | 346 (0%) | 1.07% | -$6,203.95 (-56%) | Hold to the close: -$6,203.95 (-56%) |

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
| Volatility model | 53438 | 4.5% | 0.4% (220) | -634% | ❌ Worse |
| Momentum model | 53438 | 4.4% | 0.4% (220) | -659% | ❌ Worse |
| Mean-reversion model | 53438 | 7.9% | 0.4% (220) | -775% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53438 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12149 | 99 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6436 | 62 | +25% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3723 | 39 | +57% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 10035 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6104 | 53 | +15% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3967 | 35 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 22056 | 144 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15376 | 118 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10144 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53696 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21743 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91683 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,203.95 | -56% | — |
| Sell at 2¢ | 3923 | 4% | -$9,579.97 | -87% | 47 sec |
| Sell at 3¢ | 2620 | 3% | -$9,578.15 | -87% | 49 sec |
| Sell at 5¢ | 1740 | 2% | -$9,440.95 | -85% | 63 sec |
| Sell at 10¢ | 1035 | 1% | -$9,090.10 | -82% | 66 sec |
| Sell at 25¢ | 564 | 1% | -$8,383.11 | -76% | 80 sec |
| Sell at 50¢ | 360 | 0% | -$7,553.95 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5270 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30029 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22245 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34124 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5996 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 5995 | 27 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5985 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5980 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5972 | 19 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5972 | 27 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5936 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5934 | 32 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 5926 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3180 | 11 | 4% | 2% | -56% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2640 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1806 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46340 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45343 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7163 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8037 | 33 | 3% | 1% | -31% | -89% | -89% |
| 0.1–0.2% | 12953 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17558 | 84 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7924 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22264 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25027 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,459 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 9:14:56 PM | ZEC | DOWN | 3 sec | +0.182% | 0¢ | ❌ Lost | $0.00 |
| 12/25 9:14:24 PM | BRENT | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 9:12:44 PM | BTC | UP | 2.3 min | -0.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:12:44 PM | DOGE | UP | 2.3 min | -0.458% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:12:44 PM | ETH | UP | 2.3 min | -0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:12:44 PM | HYPE | UP | 2.3 min | -0.420% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 9:12:44 PM | NEAR | UP | 2.3 min | -0.521% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:12:44 PM | ZEC | UP | 2.3 min | -0.482% | 100¢ | ✅ Won | $13.85 |
| 12/25 9:12:28 PM | XRP | UP | 2.5 min | -0.336% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:11:57 PM | BNB | UP | 3.0 min | -0.362% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:11:41 PM | SOL | UP | 3.3 min | -0.421% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:56:15 PM | ZEC | UP | 3.7 min | -1.061% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:55:59 PM | HYPE | UP | 4.0 min | -0.618% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:59 PM | BNB | UP | 5.0 min | -0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:59 PM | BTC | UP | 5.0 min | -0.542% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:59 PM | NEAR | UP | 5.0 min | -0.586% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:42 PM | ETH | UP | 5.3 min | -0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:42 PM | XRP | UP | 5.3 min | -0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:22 PM | SOL | UP | 5.6 min | -0.352% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:54:06 PM | DOGE | UP | 5.9 min | -0.363% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:44:10 PM | BNB | DOWN | 50 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:44:10 PM | XRP | DOWN | 50 sec | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:43:54 PM | BTC | DOWN | 66 sec | +0.117% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:43:54 PM | HYPE | DOWN | 66 sec | +0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:43:00 PM | SOL | DOWN | 2.0 min | +0.163% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:42:44 PM | NEAR | DOWN | 2.3 min | +0.310% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:42:28 PM | ZEC | DOWN | 2.5 min | +0.574% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:41:54 PM | WTI | DOWN | 3.1 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/25 8:41:06 PM | DOGE | DOWN | 3.9 min | +0.257% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:41:06 PM | ETH | DOWN | 3.9 min | +0.250% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
