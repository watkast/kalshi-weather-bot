# 15-Minute 1¢ Study

*Updated Sun Dec 6, 11:19 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5399 finished bets | 1% | $212.40 | +36% | +3.93¢ | $85.10 / $127.30 |

*Expect about **78 buys a day** (~$11.66/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5137 | $98.75 | +18% |
| Volatility model ≥ 2%, hold to the close | 10112 | $1.60 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5399 | -$46.85 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74670 | 74619 | 273 (0%) | 1.07% | -$5,193.15 (-58%) | Hold to the close: -$5,193.15 (-58%) |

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
| Volatility model | 44274 | 4.5% | 0.4% (177) | -654% | ❌ Worse |
| Momentum model | 44274 | 4.4% | 0.4% (177) | -678% | ❌ Worse |
| Mean-reversion model | 44274 | 7.9% | 0.4% (177) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44274 | 177 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10112 | 86 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5399 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3114 | 35 | +68% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8427 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5137 | 46 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3335 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18160 | 120 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12643 | 98 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8365 | 71 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44486 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74619 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 273 | 0% | -$5,193.15 | -58% | — |
| Sell at 2¢ | 3095 | 4% | -$7,888.45 | -88% | 47 sec |
| Sell at 3¢ | 2071 | 3% | -$7,885.46 | -87% | 49 sec |
| Sell at 5¢ | 1397 | 2% | -$7,757.10 | -86% | 63 sec |
| Sell at 10¢ | 844 | 1% | -$7,475.51 | -83% | 65 sec |
| Sell at 25¢ | 457 | 1% | -$6,900.48 | -77% | 80 sec |
| Sell at 50¢ | 292 | 0% | -$6,246.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3996 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24272 | 120 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18464 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27874 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4978 | 23 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4963 | 17 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4958 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4951 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4949 | 23 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4944 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4916 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4914 | 20 | 5% | 2% | -46% | -86% | -86% |
| XRP | 4913 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2590 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2183 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2129 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1619 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1254 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 139 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37973 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36646 | 131 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6264 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6900 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10806 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14023 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6478 | 27 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17492 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18076 | 76 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20405 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,268 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 11:14:16 AM | BNB | UP | 44 sec | -0.116% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:14:16 AM | XRP | DOWN | 44 sec | +0.168% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:14:00 AM | DOGE | DOWN | 60 sec | +0.220% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:13:44 AM | BTC | UP | 76 sec | -0.194% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:13:44 AM | ETH | DOWN | 76 sec | +0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:11:52 AM | NEAR | DOWN | 3.1 min | +0.516% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:09:11 AM | ZEC | DOWN | 5.8 min | +1.387% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:07:04 AM | HYPE | DOWN | 7.9 min | +0.921% | 6¢ | ❌ Lost | -$0.15 |
| 12/6 10:59:22 AM | HYPE | UP | 38 sec | -0.191% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:59:22 AM | SOL | UP | 38 sec | -0.180% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:59:22 AM | BNB | UP | 38 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:58:51 AM | DOGE | DOWN | 68 sec | +0.243% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:58:35 AM | BTC | UP | 84 sec | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:58:01 AM | ETH | UP | 2.0 min | -0.233% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:57:45 AM | NEAR | DOWN | 2.2 min | +0.454% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:57:29 AM | ZEC | UP | 2.5 min | -0.646% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:56:24 AM | XRP | UP | 3.6 min | -0.490% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:44:06 AM | XRP | UP | 54 sec | -0.206% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:43:48 AM | DOGE | UP | 72 sec | -0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:43:32 AM | ETH | UP | 88 sec | -0.290% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:43:32 AM | BNB | UP | 88 sec | -0.325% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:43:01 AM | BTC | UP | 2.0 min | -0.331% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:42:45 AM | ZEC | UP | 2.2 min | -0.623% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:42:13 AM | SOL | UP | 2.8 min | -0.427% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:57 AM | HYPE | UP | 3.0 min | -0.475% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:39 AM | NEAR | UP | 3.4 min | -0.752% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:29:44 AM | HYPE | DOWN | 15 sec | +0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:29:44 AM | SOL | DOWN | 15 sec | +0.001% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:29:28 AM | BTC | UP | 32 sec | -0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:29:12 AM | DOGE | UP | 48 sec | -0.141% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
