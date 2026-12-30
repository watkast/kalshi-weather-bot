# 15-Minute 1¢ Study

*Updated Tue Dec 29, 7:18 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6775 finished bets | 1% | $149.55 | +20% | +2.21¢ | $111.70 / $37.85 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6396 | $67.75 | +10% |
| Momentum model ≥ 2%, hold to the close | 10507 | -$107.30 | -9% |
| Volatility model ≥ 2%, hold to the close | 12752 | -$110.65 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95997 | 95908 | 364 (0%) | 1.07% | -$6,446.20 (-56%) | Hold to the close: -$6,446.20 (-56%) |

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
| Volatility model | 56101 | 4.5% | 0.4% (229) | -639% | ❌ Worse |
| Momentum model | 56101 | 4.4% | 0.4% (229) | -662% | ❌ Worse |
| Mean-reversion model | 56101 | 7.9% | 0.4% (229) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56101 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12752 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6775 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3925 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10507 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6396 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4158 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23160 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16169 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10666 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56360 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22585 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16963 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95908 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,446.20 | -56% | — |
| Sell at 2¢ | 4162 | 4% | -$10,012.08 | -87% | 47 sec |
| Sell at 3¢ | 2793 | 3% | -$9,990.93 | -87% | 49 sec |
| Sell at 5¢ | 1851 | 2% | -$9,835.05 | -85% | 63 sec |
| Sell at 10¢ | 1095 | 1% | -$9,435.75 | -82% | 66 sec |
| Sell at 25¢ | 592 | 1% | -$8,700.68 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,834.95 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5633 | 24 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 31531 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23158 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35570 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6293 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6288 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6283 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6272 | 28 | 5% | 2% | -41% | -86% | -86% |
| SOL | 6270 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6267 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6236 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6228 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6223 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3289 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3223 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3165 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2889 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2831 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2808 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2745 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2728 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2728 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2640 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2358 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2220 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1906 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 823 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 705 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 565 | 2 | 2% | 1% | -67% | -80% | -80% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48472 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47436 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7543 | 27 | 1% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8514 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13713 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18420 | 87 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 8108 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26270 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,608 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 7:14:55 PM | BTC | DOWN | 4 sec | +0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:55 PM | SILVER | UP | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:55 PM | USDMXN | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:55 PM | XRP | UP | 4 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:26 PM | ETH | DOWN | 34 sec | +0.043% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:10 PM | NEAR | UP | 50 sec | -0.316% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:13:54 PM | EURUSD | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:54 PM | GOLD | UP | 66 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:39 PM | BNB | UP | 80 sec | -0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:39 PM | ZEC | UP | 80 sec | -0.333% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:13:14 PM | DOGE | UP | 1.8 min | -0.152% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:12:58 PM | SOL | UP | 2.0 min | -0.159% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:12:42 PM | USDJPY | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:11:48 PM | GBPUSD | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:11:48 PM | HYPE | UP | 3.2 min | -0.323% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:11:48 PM | PALLADIUM | UP | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:11:32 PM | NATGAS | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:09:38 PM | PLATINUM | UP | 5.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:09:22 PM | WTI | UP | 5.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:08:51 PM | BRENT | UP | 6.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:59:37 PM | BRENT | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:59:37 PM | NATGAS | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:59:21 PM | USDMXN | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:59:05 PM | GBPUSD | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:59:05 PM | USDCAD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:50 PM | ZEC | UP | 69 sec | -0.302% | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:58:26 PM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:10 PM | PLATINUM | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:57:37 PM | BTC | UP | 2.4 min | -0.207% | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:57:37 PM | ETH | UP | 2.4 min | -0.225% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
