# 15-Minute 1¢ Study

*Updated Mon Dec 14, 11:06 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5674 finished bets | 1% | $185.40 | +30% | +3.27¢ | $70.85 / $114.55 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5405 | $87.10 | +15% |
| Volatility model ≥ 2%, hold to the close | 10671 | -$60.05 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5674 | -$73.85 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79760 | 79690 | 286 (0%) | 1.07% | -$5,614.30 (-58%) | Hold to the close: -$5,614.30 (-58%) |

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
| Volatility model | 46944 | 4.5% | 0.4% (182) | -665% | ❌ Worse |
| Momentum model | 46944 | 4.4% | 0.4% (182) | -688% | ❌ Worse |
| Mean-reversion model | 46944 | 7.9% | 0.4% (182) | -813% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46944 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10671 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5674 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3277 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8874 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5405 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3518 | 31 | +29% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19289 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13433 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8861 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47156 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18862 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13672 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79690 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,614.30 | -58% | — |
| Sell at 2¢ | 3340 | 4% | -$8,413.90 | -87% | 47 sec |
| Sell at 3¢ | 2232 | 3% | -$8,411.82 | -87% | 49 sec |
| Sell at 5¢ | 1502 | 2% | -$8,278.00 | -86% | 63 sec |
| Sell at 10¢ | 902 | 1% | -$7,988.68 | -83% | 65 sec |
| Sell at 25¢ | 483 | 1% | -$7,389.57 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,726.30 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4349 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26012 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19656 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29660 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5271 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5266 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5255 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5248 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5245 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5243 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5211 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5209 | 25 | 5% | 2% | -34% | -86% | -87% |
| NEAR | 5208 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2757 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2745 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2695 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2450 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2401 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2362 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2309 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2294 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2281 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2220 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1894 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1781 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1405 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 644 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 637 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 617 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 585 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 235 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40450 | 152 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39240 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6516 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7231 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11386 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15089 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6919 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20035 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21931 | 57 | 4% | 2% | -70% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,306 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 10:59:50 PM | DOGE | DOWN | 9 sec | -0.029% | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:59:50 PM | SOL | DOWN | 9 sec | +0.053% | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:59:50 PM | NEAR | UP | 9 sec | -0.065% | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:59:34 PM | BTC | DOWN | 25 sec | +0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:59:18 PM | PALLADIUM | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:59:18 PM | ZEC | UP | 41 sec | -0.223% | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:59:01 PM | XRP | UP | 58 sec | -0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:59:01 PM | BNB | UP | 58 sec | -0.408% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:58:29 PM | BRENT | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:58:29 PM | SILVER | DOWN | 1.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:58:29 PM | WTI | DOWN | 1.5 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:58:13 PM | GBPUSD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:58:13 PM | EURUSD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:58:13 PM | USDMXN | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:57:55 PM | ETH | DOWN | 2.1 min | +0.174% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:56:35 PM | USDCAD | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:56:03 PM | NATGAS | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:55:23 PM | COPPER | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:55:07 PM | HYPE | DOWN | 4.9 min | +0.540% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:52:22 PM | AUDUSD | DOWN | 7.6 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/14 10:44:48 PM | HYPE | DOWN | 12 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:44:48 PM | WTI | UP | 12 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:44:32 PM | AUDUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:44:32 PM | NEAR | UP | 28 sec | -0.226% | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:43:59 PM | ZEC | UP | 61 sec | -0.293% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:43:59 PM | SOL | UP | 61 sec | -0.206% | 0¢ | ❌ Lost | $0.00 |
| 12/14 10:43:43 PM | PLATINUM | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 10:43:43 PM | GOLD | UP | 77 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:43:27 PM | ETH | UP | 1.6 min | -0.193% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 10:43:11 PM | COPPER | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
