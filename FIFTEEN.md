# 15-Minute 1¢ Study

*Updated Mon Dec 28, 12:40 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6675 finished bets | 1% | $145.30 | +20% | +2.18¢ | $102.95 / $42.35 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6305 | $76.15 | +11% |
| Volatility model ≥ 2%, hold to the close | 12547 | -$100.95 | -7% |
| Momentum model ≥ 2%, hold to the close | 10348 | -$104.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93788 | 93697 | 350 (0%) | 1.07% | -$6,375.20 (-57%) | Hold to the close: -$6,375.20 (-57%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 55099 | 4.5% | 0.4% (224) | -640% | ❌ Worse |
| Momentum model | 55099 | 4.4% | 0.4% (224) | -664% | ❌ Worse |
| Mean-reversion model | 55099 | 7.9% | 0.4% (224) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55099 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12547 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6675 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3861 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10348 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6305 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4101 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22772 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15895 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10505 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55357 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21942 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16398 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93697 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 350 | 0% | -$6,375.20 | -57% | — |
| Sell at 2¢ | 4034 | 4% | -$9,778.36 | -87% | 47 sec |
| Sell at 3¢ | 2707 | 3% | -$9,771.47 | -87% | 49 sec |
| Sell at 5¢ | 1790 | 2% | -$9,635.70 | -85% | 63 sec |
| Sell at 10¢ | 1060 | 1% | -$9,284.60 | -82% | 66 sec |
| Sell at 25¢ | 575 | 1% | -$8,559.95 | -76% | 80 sec |
| Sell at 50¢ | 366 | 0% | -$7,726.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5440 | 21 | 10% | 4% | -64% | -82% | -83% |
| 2–5 min | 30762 | 154 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 22718 | 84 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34762 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6181 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6177 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6169 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6159 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6158 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6157 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6125 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6118 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6113 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3211 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3145 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3074 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2801 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2762 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2728 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2664 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2656 | 7 | 2% | 1% | -75% | -82% | -83% |
| USDJPY | 2651 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2559 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2275 | 10 | 3% | 1% | -59% | -91% | -91% |
| USDCAD | 2137 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1832 | 4 | 2% | 1% | -80% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 510 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47351 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46346 | 157 | 4% | 2% | -61% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7412 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8362 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13441 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18047 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8034 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23311 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,662 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 12:40:16 AM | USDJPY | DOWN | 4.7 min | — | — | In play | — |
| 12/28 12:39:42 AM | WTI | DOWN | 5.3 min | — | — | In play | — |
| 12/28 12:29:57 AM | EURUSD | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:57 AM | NEAR | DOWN | 3 sec | +0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:29:57 AM | USDJPY | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:37 AM | GOLD | UP | 23 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:29:05 AM | PALLADIUM | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:28:49 AM | BTC | UP | 71 sec | -0.247% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:28:49 AM | SILVER | UP | 71 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:28:26 AM | GBPUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:28:10 AM | PLATINUM | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:28:10 AM | USDMXN | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:27:54 AM | AUDUSD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:27:54 AM | NATGAS | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:27:39 AM | USDCAD | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:30 AM | BNB | UP | 3.5 min | -0.282% | 2¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:30 AM | COPPER | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:30 AM | DOGE | UP | 3.5 min | -0.539% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:30 AM | HYPE | UP | 3.5 min | -0.574% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:30 AM | SOL | UP | 3.5 min | -0.467% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:30 AM | XRP | UP | 3.5 min | -0.585% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:12 AM | ETH | UP | 3.8 min | -0.339% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:26:12 AM | ZEC | UP | 3.8 min | -0.650% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:23:11 AM | WTI | UP | 6.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:22:38 AM | BRENT | UP | 7.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:13:07 AM | GOLD | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:12:51 AM | USDCAD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:12:36 AM | GBPUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:12:36 AM | HYPE | UP | 2.4 min | -0.607% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:12:19 AM | NATGAS | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
