# 15-Minute 1¢ Study

*Updated Thu Dec 10, 7:35 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5560 finished bets | 1% | $197.85 | +33% | +3.56¢ | $77.45 / $120.40 |

*Expect about **75 buys a day** (~$11.30/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5292 | $98.95 | +18% |
| Volatility model ≥ 2%, hold to the close | 10458 | -$35.75 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5560 | -$61.40 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77970 | 77900 | 283 (0%) | 1.07% | -$5,449.60 (-58%) | Hold to the close: -$5,449.60 (-58%) |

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
| Volatility model | 45795 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 45795 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45795 | 7.9% | 0.4% (181) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45795 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10458 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5560 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3203 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8688 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5292 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3433 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18837 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13118 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8668 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46007 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18531 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13362 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77900 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,449.60 | -58% | — |
| Sell at 2¢ | 3258 | 4% | -$8,242.52 | -88% | 47 sec |
| Sell at 3¢ | 2181 | 3% | -$8,239.01 | -88% | 49 sec |
| Sell at 5¢ | 1467 | 2% | -$8,108.05 | -86% | 63 sec |
| Sell at 10¢ | 886 | 1% | -$7,816.94 | -83% | 65 sec |
| Sell at 25¢ | 477 | 1% | -$7,216.73 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,547.10 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4247 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25402 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19226 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29012 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5143 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5135 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5127 | 21 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 5124 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5117 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5114 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5083 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5083 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5081 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2712 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2701 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2652 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2407 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2359 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2312 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2270 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2259 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2244 | 11 | 2% | 1% | -54% | -79% | -79% |
| PALLADIUM | 2179 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1850 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1739 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1366 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 633 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 616 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 597 | 3 | 4% | 2% | -53% | -94% | -95% |
| 2YRRATE | 577 | 4 | 3% | 2% | -35% | -62% | -61% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 208 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39527 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38373 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6371 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7049 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11070 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14654 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6848 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21307 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,224 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/10 7:29:45 PM | NATGAS | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:29:25 PM | USDMXN | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:29:25 PM | GOLD | DOWN | 34 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/10 7:28:37 PM | USDCAD | DOWN | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:28:18 PM | HYPE | DOWN | 1.7 min | +0.278% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:28:18 PM | COPPER | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:28:18 PM | SILVER | DOWN | 1.7 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/10 7:27:46 PM | PALLADIUM | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:27:46 PM | XRP | DOWN | 2.2 min | +0.231% | 1¢ | ❌ Lost | $0.00 |
| 12/10 7:27:30 PM | DOGE | DOWN | 2.5 min | +0.290% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:27:30 PM | SOL | DOWN | 2.5 min | +0.385% | 0¢ | ❌ Lost | $0.00 |
| 12/10 7:27:30 PM | NEAR | DOWN | 2.5 min | +0.221% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:27:15 PM | USDJPY | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:27:15 PM | BTC | DOWN | 2.8 min | +0.339% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:26:43 PM | BNB | DOWN | 3.3 min | +0.106% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:26:27 PM | ETH | DOWN | 3.5 min | +0.334% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:26:11 PM | ZEC | DOWN | 3.8 min | +0.622% | 2¢ | ❌ Lost | -$0.15 |
| 12/10 7:14:44 PM | USDJPY | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:13:53 PM | HYPE | UP | 66 sec | -0.129% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:13:37 PM | AUDUSD | UP | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:13:37 PM | NEAR | UP | 83 sec | -0.485% | 0¢ | ❌ Lost | $0.00 |
| 12/10 7:13:18 PM | ZEC | UP | 1.7 min | -0.415% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:11:39 PM | BRENT | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:11:39 PM | USDMXN | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:10:46 PM | WTI | UP | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:10:46 PM | EURUSD | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:10:15 PM | COPPER | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:10:15 PM | GBPUSD | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:10:15 PM | BTC | UP | 4.7 min | -0.738% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:09:55 PM | XRP | UP | 5.1 min | -0.550% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
