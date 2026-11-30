# 15-Minute 1¢ Study

*Updated Mon Nov 30, 11:08 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5242 finished bets | 1% | $201.35 | +35% | +3.84¢ | $94.85 / $106.50 |

*Expect about **83 buys a day** (~$12.39/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4958 | $104.25 | +20% |
| Volatility model ≥ 2%, hold to the close | 9760 | $2.80 | +0% |
| Momentum model ≥ 2%, hold to the close | 8109 | -$49.25 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71427 | 71390 | 263 (0%) | 1.07% | -$4,947.50 (-57%) | Hold to the close: -$4,947.50 (-57%) |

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
| Volatility model | 42333 | 4.6% | 0.4% (171) | -663% | ❌ Worse |
| Momentum model | 42333 | 4.5% | 0.4% (171) | -686% | ❌ Worse |
| Mean-reversion model | 42333 | 7.9% | 0.4% (171) | -805% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42333 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9760 | 83 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5242 | 55 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3038 | 34 | +67% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8109 | 62 | -5% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4958 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3236 | 30 | +35% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17372 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12107 | 95 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8031 | 68 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42545 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16926 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11919 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71390 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,947.50 | -57% | — |
| Sell at 2¢ | 2932 | 4% | -$7,545.18 | -87% | 47 sec |
| Sell at 3¢ | 1977 | 3% | -$7,536.47 | -87% | 49 sec |
| Sell at 5¢ | 1335 | 2% | -$7,411.75 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,125.23 | -83% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,578.48 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,962.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3744 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23159 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17719 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26755 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4765 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4748 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4743 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4733 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4733 | 22 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4727 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4705 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4697 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4694 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2495 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2482 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2439 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2205 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2170 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2113 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2094 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2068 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2053 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 1998 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1646 | 7 | 2% | 1% | -60% | -91% | -91% |
| USDCAD | 1539 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1160 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 566 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 530 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 526 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 516 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 152 | 1 | 2% | 1% | -39% | -97% | -97% |
| USDMXN | 93 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36316 | 136 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35074 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6155 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6756 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10544 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13421 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5654 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17018 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16965 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17513 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19894 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,186 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/30 10:59:57 AM | PALLADIUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:59:42 AM | DOGE | DOWN | 17 sec | -0.043% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 10:59:42 AM | USDJPY | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:59:42 AM | ZEC | UP | 17 sec | -0.241% | 0¢ | ❌ Lost | $0.00 |
| 11/30 10:59:42 AM | COPPER | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:59:26 AM | USDCAD | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:59:26 AM | 30YRRATE | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:59:10 AM | HYPE | DOWN | 49 sec | +0.295% | 0¢ | ❌ Lost | $0.00 |
| 11/30 10:59:10 AM | ETH | DOWN | 49 sec | +0.145% | 0¢ | ❌ Lost | $0.00 |
| 11/30 10:59:10 AM | NEAR | DOWN | 49 sec | +0.285% | 0¢ | ❌ Lost | $0.00 |
| 11/30 10:59:10 AM | BNB | DOWN | 49 sec | +0.042% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 10:58:54 AM | EURUSD | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:58:54 AM | GBPUSD | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:58:22 AM | AUDUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:57:22 AM | BTC | UP | 2.6 min | -0.250% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 10:57:06 AM | NATGAS | UP | 2.9 min | — | 3¢ | ❌ Lost | -$0.15 |
| 11/30 10:54:59 AM | PLATINUM | DOWN | 5.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:54:43 AM | INX | DOWN | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:54:27 AM | GOLD | DOWN | 5.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 10:54:27 AM | SILVER | DOWN | 5.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:55 AM | AUDUSD | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:55 AM | NATGAS | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:55 AM | XRP | DOWN | 5 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 11/30 10:44:55 AM | COPPER | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:39 AM | USDJPY | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:39 AM | INX | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:23 AM | GBPUSD | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:08 AM | GOLD | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:08 AM | ZEC | UP | 51 sec | -0.313% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 10:44:08 AM | SILVER | DOWN | 51 sec | — | 2¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
