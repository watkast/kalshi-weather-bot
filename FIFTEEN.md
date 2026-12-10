# 15-Minute 1¢ Study

*Updated Thu Dec 10, 3:36 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5548 finished bets | 1% | $199.35 | +33% | +3.59¢ | $77.90 / $121.45 |

*Expect about **76 buys a day** (~$11.38/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5287 | $99.40 | +18% |
| Volatility model ≥ 2%, hold to the close | 10439 | -$33.65 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5548 | -$59.90 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77678 | 77607 | 282 (0%) | 1.07% | -$5,427.75 (-58%) | Hold to the close: -$5,427.75 (-58%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 45673 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45673 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45673 | 7.9% | 0.4% (181) | -800% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45673 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10439 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5548 | 57 | +33% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3198 | 35 | +65% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8674 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5287 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3429 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18800 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13089 | 100 | -15% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8643 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45885 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18448 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13274 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77607 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 282 | 0% | -$5,427.75 | -58% | — |
| Sell at 2¢ | 3252 | 4% | -$8,208.23 | -88% | 47 sec |
| Sell at 3¢ | 2179 | 3% | -$8,203.94 | -88% | 49 sec |
| Sell at 5¢ | 1465 | 2% | -$8,073.50 | -86% | 63 sec |
| Sell at 10¢ | 885 | 1% | -$7,782.40 | -83% | 65 sec |
| Sell at 25¢ | 476 | 1% | -$7,184.19 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,525.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4222 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25287 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19143 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28942 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5129 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5121 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5113 | 21 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 5110 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5105 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5100 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5070 | 25 | 6% | 2% | -32% | -86% | -87% |
| XRP | 5070 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5067 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2701 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2691 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2640 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2399 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2350 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2300 | 8 | 3% | 1% | -68% | -95% | -95% |
| COPPER | 2261 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2249 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2233 | 11 | 3% | 1% | -54% | -79% | -79% |
| PALLADIUM | 2169 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1842 | 8 | 2% | 1% | -59% | -91% | -90% |
| USDCAD | 1727 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1354 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 626 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 607 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 589 | 3 | 4% | 2% | -52% | -94% | -95% |
| 2YRRATE | 572 | 4 | 3% | 2% | -35% | -61% | -61% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 200 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39382 | 149 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38225 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6362 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7036 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11033 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14609 | 62 | 7% | 3% | -51% | -85% | -85% |
| Over 0.5% | 6830 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19291 | 58 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,235 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/10 3:29:30 AM | BRENT | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:29:30 AM | AUDUSD | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:29:30 AM | XRP | UP | 30 sec | -0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/10 3:29:11 AM | BTC | DOWN | 49 sec | +0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/10 3:28:55 AM | WTI | DOWN | 65 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/10 3:28:07 AM | ETH | DOWN | 1.9 min | +0.160% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:28:07 AM | DOGE | DOWN | 1.9 min | +0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:27:51 AM | NATGAS | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:27:35 AM | ZEC | DOWN | 2.4 min | +0.405% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:26:30 AM | HYPE | DOWN | 3.5 min | +0.341% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:26:30 AM | SOL | DOWN | 3.5 min | +0.303% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:26:14 AM | PALLADIUM | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:26:14 AM | GBPUSD | DOWN | 3.8 min | — | 10¢ | ❌ Lost | -$0.15 |
| 12/10 3:25:40 AM | PLATINUM | DOWN | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:25:24 AM | SILVER | DOWN | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:25:24 AM | BNB | DOWN | 4.6 min | +0.182% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:49 AM | NATGAS | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:49 AM | GBPUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:33 AM | XRP | UP | 26 sec | -0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/10 3:14:33 AM | USDJPY | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:17 AM | DOGE | UP | 43 sec | -0.096% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:17 AM | SOL | UP | 43 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/10 3:14:00 AM | NEAR | UP | 60 sec | -0.441% | 0¢ | ❌ Lost | $0.00 |
| 12/10 3:14:00 AM | BRENT | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:00 AM | WTI | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:14:00 AM | HYPE | DOWN | 60 sec | +0.147% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 3:13:44 AM | PALLADIUM | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:13:28 AM | ZEC | UP | 1.5 min | -0.386% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:11:49 AM | AUDUSD | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 3:11:33 AM | USDMXN | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
