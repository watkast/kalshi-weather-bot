# 15-Minute 1¢ Study

*Updated Thu Dec 10, 12:49 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5546 finished bets | 1% | $199.65 | +33% | +3.60¢ | $78.05 / $121.60 |

*Expect about **76 buys a day** (~$11.39/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5287 | $99.40 | +18% |
| Volatility model ≥ 2%, hold to the close | 10433 | -$32.75 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5546 | -$59.60 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77616 | 77546 | 282 (0%) | 1.07% | -$5,420.25 (-58%) | Hold to the close: -$5,420.25 (-58%) |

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
| Volatility model | 45648 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 45648 | 4.4% | 0.4% (181) | -680% | ❌ Worse |
| Mean-reversion model | 45648 | 7.9% | 0.4% (181) | -800% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45648 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10433 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5546 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3198 | 35 | +65% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8673 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5287 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3429 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18789 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13078 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8638 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45860 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18427 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13259 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77546 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 282 | 0% | -$5,420.25 | -58% | — |
| Sell at 2¢ | 3246 | 4% | -$8,202.29 | -88% | 47 sec |
| Sell at 3¢ | 2173 | 3% | -$8,198.78 | -88% | 49 sec |
| Sell at 5¢ | 1460 | 2% | -$8,069.25 | -86% | 63 sec |
| Sell at 10¢ | 881 | 1% | -$7,780.14 | -83% | 65 sec |
| Sell at 25¢ | 476 | 1% | -$7,176.69 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,517.75 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4213 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25264 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19132 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28924 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5126 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5118 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5110 | 21 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 5107 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5103 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5097 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5067 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5067 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5065 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2698 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2689 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2637 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2396 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2349 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2298 | 8 | 3% | 1% | -68% | -96% | -95% |
| COPPER | 2259 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2247 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2231 | 11 | 3% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2166 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1839 | 8 | 2% | 1% | -59% | -91% | -90% |
| USDCAD | 1726 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1351 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 625 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 606 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 588 | 3 | 4% | 2% | -52% | -94% | -95% |
| 2YRRATE | 571 | 4 | 4% | 2% | -35% | -61% | -60% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 198 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39361 | 149 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38185 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6360 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7029 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11027 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14601 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6828 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19230 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,238 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/10 12:44:50 AM | PALLADIUM | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:44:50 AM | BNB | UP | 9 sec | -0.049% | 0¢ | ❌ Lost | $0.00 |
| 12/10 12:44:34 AM | SILVER | UP | 25 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/10 12:44:34 AM | XRP | UP | 25 sec | -0.086% | 0¢ | ❌ Lost | $0.00 |
| 12/10 12:44:34 AM | SOL | DOWN | 25 sec | +0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/10 12:44:34 AM | DOGE | DOWN | 25 sec | +0.016% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:44:34 AM | COPPER | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:44:34 AM | BRENT | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:44:18 AM | EURUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:44:18 AM | NEAR | DOWN | 41 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/10 12:44:02 AM | AUDUSD | UP | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:43:45 AM | BTC | UP | 74 sec | -0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:43:13 AM | USDJPY | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:43:13 AM | USDMXN | UP | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:43:13 AM | GBPUSD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 12:43:13 AM | ETH | UP | 1.8 min | -0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:42:57 AM | HYPE | UP | 2.0 min | -0.313% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:42:08 AM | ZEC | DOWN | 2.9 min | +0.594% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:42:08 AM | GOLD | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 12:42:08 AM | PLATINUM | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 4:25:32 PM | PLATINUM | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 4:25:16 PM | BNB | DOWN | 4.7 min | +0.287% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 4:24:44 PM | GBPUSD | DOWN | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 4:23:08 PM | GOLD | DOWN | 6.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 4:23:08 PM | SILVER | DOWN | 6.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 4:14:53 PM | NEAR | UP | 6 sec | -0.237% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 4:14:53 PM | BRENT | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 4:14:05 PM | ZEC | UP | 54 sec | -0.433% | 0¢ | ❌ Lost | $0.00 |
| 12/9 4:14:05 PM | HYPE | UP | 54 sec | -0.226% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 4:12:45 PM | EURUSD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
