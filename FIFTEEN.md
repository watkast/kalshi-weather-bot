# 15-Minute 1¢ Study

*Updated Fri Jan 1, 4:10 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6950 finished bets | 1% | $130.35 | +17% | +1.88¢ | $129.50 / $0.85 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6557 | $64.80 | +9% |
| Momentum model ≥ 2%, hold to the close | 10790 | -$112.00 | -9% |
| Volatility model ≥ 2%, hold to the close | 13134 | -$143.45 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 99019 | 98928 | 381 (0%) | 1.07% | -$6,567.45 (-55%) | Hold to the close: -$6,567.45 (-55%) |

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
| Volatility model | 57761 | 4.4% | 0.4% (233) | -639% | ❌ Worse |
| Momentum model | 57761 | 4.3% | 0.4% (233) | -662% | ❌ Worse |
| Mean-reversion model | 57761 | 7.9% | 0.4% (233) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57761 | 233 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13134 | 101 | -9% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6950 | 63 | +17% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 4014 | 39 | +45% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10790 | 79 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6557 | 54 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4253 | 35 | +20% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23900 | 147 | -32% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16709 | 120 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 11034 | 85 | -12% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 58020 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23348 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98928 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 381 | 0% | -$6,567.45 | -55% | — |
| Sell at 2¢ | 4325 | 4% | -$10,258.95 | -86% | 47 sec |
| Sell at 3¢ | 2898 | 3% | -$10,225.23 | -86% | 49 sec |
| Sell at 5¢ | 1920 | 2% | -$10,051.45 | -84% | 63 sec |
| Sell at 10¢ | 1135 | 1% | -$9,630.60 | -81% | 67 sec |
| Sell at 25¢ | 608 | 1% | -$8,866.97 | -75% | 81 sec |
| Sell at 50¢ | 387 | 0% | -$7,973.20 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5935 | 26 | 11% | 4% | -59% | -81% | -82% |
| 2–5 min | 32585 | 165 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23797 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36595 | 102 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6476 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6473 | 25 | 5% | 2% | -49% | -88% | -87% |
| ETH | 6467 | 28 | 7% | 3% | -45% | -82% | -82% |
| BNB | 6456 | 28 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6454 | 25 | 5% | 2% | -49% | -86% | -86% |
| DOGE | 6453 | 20 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6419 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6414 | 33 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 6408 | 25 | 5% | 2% | -48% | -86% | -86% |
| WTI | 3409 | 14 | 4% | 2% | -48% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2836 | 12 | 3% | 1% | -61% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 2017 | 7 | 3% | 1% | -68% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 50018 | 208 | 5% | 2% | -52% | -86% | -86% |
| DOWN (bought NO) | 48910 | 173 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7686 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8713 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 14108 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 19078 | 89 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8373 | 35 | 8% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24543 | 74 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 23327 | 111 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23847 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27211 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,686 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 1/1 3:59:43 PM | ZEC | DOWN | 17 sec | +0.060% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 3:59:19 PM | NEAR | DOWN | 41 sec | +0.144% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 3:59:03 PM | SOL | UP | 57 sec | -0.204% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:58:32 PM | DOGE | UP | 87 sec | -0.542% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:58:07 PM | BTC | DOWN | 1.9 min | +0.242% | 48¢ | ❌ Lost | -$0.15 |
| 1/1 3:57:51 PM | HYPE | DOWN | 2.1 min | +0.451% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:43:03 PM | HYPE | UP | 1.9 min | -0.842% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:43:03 PM | NEAR | UP | 1.9 min | -1.530% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:43:03 PM | ZEC | UP | 1.9 min | -1.049% | 4¢ | ❌ Lost | -$0.15 |
| 1/1 3:42:31 PM | BNB | UP | 2.5 min | -0.485% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:42:31 PM | SOL | UP | 2.5 min | -0.538% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:42:15 PM | BTC | UP | 2.8 min | -0.420% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 3:42:15 PM | DOGE | UP | 2.8 min | -0.422% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:41:47 PM | XRP | UP | 3.2 min | -0.326% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:41:31 PM | ETH | UP | 3.5 min | -0.337% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:29:01 PM | NEAR | DOWN | 59 sec | +0.139% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:28:26 PM | DOGE | DOWN | 1.6 min | +0.292% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:27:52 PM | HYPE | DOWN | 2.1 min | +0.339% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:24:59 PM | XRP | DOWN | 5.0 min | +0.313% | 15¢ | ❌ Lost | -$0.15 |
| 1/1 3:24:59 PM | ZEC | DOWN | 5.0 min | +0.698% | 18¢ | ❌ Lost | -$0.15 |
| 1/1 3:24:43 PM | BTC | DOWN | 5.3 min | +0.447% | 15¢ | ❌ Lost | -$0.15 |
| 1/1 3:24:43 PM | SOL | DOWN | 5.3 min | +0.486% | 19¢ | ❌ Lost | -$0.15 |
| 1/1 3:24:27 PM | BNB | DOWN | 5.5 min | +0.356% | 2¢ | ❌ Lost | -$0.15 |
| 1/1 3:24:11 PM | ETH | DOWN | 5.8 min | +0.468% | 7¢ | ❌ Lost | -$0.15 |
| 1/1 3:14:05 PM | BTC | UP | 54 sec | -0.222% | 0¢ | ❌ Lost | $0.00 |
| 1/1 3:14:05 PM | ETH | UP | 54 sec | -0.187% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:12:31 PM | DOGE | UP | 2.5 min | -0.414% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:12:31 PM | SOL | UP | 2.5 min | -0.358% | 4¢ | ❌ Lost | -$0.15 |
| 1/1 3:12:16 PM | NEAR | UP | 2.7 min | -0.715% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 3:12:00 PM | XRP | UP | 3.0 min | -0.339% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
