# 15-Minute 1¢ Study

*Updated Tue Dec 29, 3:47 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6735 finished bets | 1% | $153.30 | +21% | +2.28¢ | $113.95 / $39.35 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6362 | $70.60 | +11% |
| Momentum model ≥ 2%, hold to the close | 10448 | -$101.30 | -9% |
| Volatility model ≥ 2%, hold to the close | 12672 | -$101.80 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95052 | 94963 | 357 (0%) | 1.07% | -$6,433.35 (-56%) | Hold to the close: -$6,433.35 (-56%) |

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
| Volatility model | 55670 | 4.5% | 0.4% (226) | -640% | ❌ Worse |
| Momentum model | 55670 | 4.4% | 0.4% (226) | -664% | ❌ Worse |
| Mean-reversion model | 55670 | 7.9% | 0.4% (226) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55670 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12672 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6735 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3897 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10448 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6362 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4134 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23000 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16055 | 119 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10594 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55929 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22327 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16707 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94963 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 357 | 0% | -$6,433.35 | -56% | — |
| Sell at 2¢ | 4114 | 4% | -$9,913.71 | -87% | 47 sec |
| Sell at 3¢ | 2764 | 3% | -$9,891.39 | -87% | 49 sec |
| Sell at 5¢ | 1829 | 2% | -$9,752.50 | -85% | 63 sec |
| Sell at 10¢ | 1080 | 1% | -$9,386.55 | -82% | 66 sec |
| Sell at 25¢ | 585 | 1% | -$8,655.00 | -76% | 80 sec |
| Sell at 50¢ | 371 | 0% | -$7,807.10 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5547 | 22 | 11% | 4% | -63% | -81% | -83% |
| 2–5 min | 31217 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22950 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35234 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6244 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6242 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6235 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6223 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6222 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6218 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6190 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6180 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6175 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3257 | 12 | 4% | 2% | -54% | -79% | -79% |
| GOLD | 3191 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3128 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2854 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2800 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2775 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2711 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2706 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2695 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2608 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2323 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2183 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1872 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 807 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 769 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 543 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47997 | 195 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46966 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7486 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8458 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13578 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18279 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8066 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23749 | 69 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,639 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 3:44:40 AM | COPPER | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:43:09 AM | ZEC | UP | 1.9 min | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:41:34 AM | EURUSD | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:41:01 AM | SOL | UP | 4.0 min | -0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:40:45 AM | BTC | UP | 4.2 min | -0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:40:29 AM | NEAR | UP | 4.5 min | -0.422% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:56 AM | ETH | UP | 5.0 min | -0.273% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:40 AM | BNB | UP | 5.3 min | -0.264% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:40 AM | HYPE | UP | 5.3 min | -0.333% | 3¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:40 AM | USDJPY | DOWN | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:40 AM | XRP | UP | 5.3 min | -0.290% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:08 AM | DOGE | UP | 5.8 min | -0.341% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:39:08 AM | GBPUSD | UP | 5.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:38:36 AM | AUDUSD | UP | 6.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:38:20 AM | USDCAD | DOWN | 6.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:38:00 AM | PLATINUM | UP | 7.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:36:37 AM | PALLADIUM | UP | 8.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:36:01 AM | SILVER | UP | 9.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:35:29 AM | GOLD | UP | 9.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:29:41 AM | 30YRRATE | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:29:41 AM | 5YRRATE | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:29:41 AM | BNB | UP | 18 sec | -0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:29:41 AM | BRENT | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:29:41 AM | DOGE | DOWN | 18 sec | +0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:29:41 AM | NEAR | DOWN | 18 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:29:41 AM | WTI | UP | 18 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:29:25 AM | HYPE | UP | 34 sec | -0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:29:25 AM | USDJPY | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:29:25 AM | ZEC | DOWN | 34 sec | +0.098% | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:29:09 AM | GBPUSD | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
