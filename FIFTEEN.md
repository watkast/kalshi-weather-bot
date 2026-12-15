# 15-Minute 1¢ Study

*Updated Tue Dec 15, 1:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5682 finished bets | 1% | $184.50 | +30% | +3.25¢ | $70.55 / $113.95 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5411 | $86.50 | +15% |
| Volatility model ≥ 2%, hold to the close | 10691 | -$62.75 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5682 | -$74.75 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79967 | 79897 | 286 (0%) | 1.07% | -$5,640.40 (-58%) | Hold to the close: -$5,640.40 (-58%) |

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
| Volatility model | 47038 | 4.5% | 0.4% (182) | -666% | ❌ Worse |
| Momentum model | 47038 | 4.4% | 0.4% (182) | -689% | ❌ Worse |
| Mean-reversion model | 47038 | 7.9% | 0.4% (182) | -814% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47038 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10691 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5682 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3281 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8890 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5411 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3524 | 31 | +28% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19332 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13463 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8878 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47250 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18931 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13716 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79897 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,640.40 | -58% | — |
| Sell at 2¢ | 3350 | 4% | -$8,437.40 | -87% | 47 sec |
| Sell at 3¢ | 2237 | 3% | -$8,435.97 | -87% | 49 sec |
| Sell at 5¢ | 1505 | 2% | -$8,302.15 | -86% | 63 sec |
| Sell at 10¢ | 904 | 1% | -$8,012.16 | -83% | 66 sec |
| Sell at 25¢ | 485 | 1% | -$7,409.05 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,752.40 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4368 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26094 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19692 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29730 | 72 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5282 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5276 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5265 | 21 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 5259 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5256 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5254 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5221 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5220 | 25 | 5% | 2% | -34% | -86% | -87% |
| NEAR | 5217 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2765 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2753 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2705 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2459 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2407 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2368 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2316 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2301 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2290 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2229 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1901 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1789 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1414 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 645 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 639 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 618 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 586 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 240 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40575 | 152 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39322 | 134 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6521 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7234 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11401 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15132 | 62 | 7% | 3% | -53% | -86% | -86% |
| Over 0.5% | 6947 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20171 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22002 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,307 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 1:44:52 AM | XRP | DOWN | 7 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:44:52 AM | USDCAD | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:52 AM | BRENT | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:36 AM | NEAR | DOWN | 24 sec | +0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:44:36 AM | PLATINUM | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:36 AM | ZEC | UP | 24 sec | -0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:44:20 AM | GOLD | UP | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:04 AM | PALLADIUM | UP | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:04 AM | USDMXN | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:04 AM | EURUSD | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:43:48 AM | DOGE | DOWN | 72 sec | +0.160% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:43:33 AM | NATGAS | UP | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:43:33 AM | SOL | DOWN | 87 sec | +0.268% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:43:17 AM | HYPE | DOWN | 1.7 min | +0.357% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:39:16 AM | BNB | DOWN | 5.7 min | +0.456% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:36:27 AM | BTC | DOWN | 8.6 min | +0.936% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:35:22 AM | ETH | DOWN | 9.6 min | +0.833% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:29:53 AM | 30YRRATE | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:29:53 AM | HYPE | UP | 7 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:29:34 AM | NEAR | DOWN | 26 sec | +0.181% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:29:34 AM | XRP | UP | 26 sec | -0.068% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:29:34 AM | USDJPY | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:28:47 AM | SOL | UP | 72 sec | -0.291% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:27:58 AM | WTI | UP | 2.0 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:27:22 AM | COPPER | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:27:22 AM | USDCAD | UP | 2.6 min | — | 41¢ | ❌ Lost | -$0.15 |
| 12/15 1:26:50 AM | PALLADIUM | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:26:18 AM | SILVER | DOWN | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:26:18 AM | BRENT | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:26:02 AM | EURUSD | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
