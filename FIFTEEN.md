# 15-Minute 1¢ Study

*Updated Sun Dec 6, 3:24 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5403 finished bets | 1% | $212.25 | +36% | +3.93¢ | $84.80 / $127.45 |

*Expect about **78 buys a day** (~$11.64/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5140 | $98.60 | +18% |
| Volatility model ≥ 2%, hold to the close | 10116 | $1.45 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5403 | -$47.00 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74705 | 74654 | 274 (0%) | 1.07% | -$5,182.30 (-57%) | Hold to the close: -$5,182.30 (-57%) |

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
| Volatility model | 44309 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44309 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44309 | 7.9% | 0.4% (178) | -796% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44309 | 178 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10116 | 86 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5403 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3117 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8432 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5140 | 46 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3338 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18173 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12653 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8371 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44521 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74654 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,182.30 | -57% | — |
| Sell at 2¢ | 3098 | 4% | -$7,890.82 | -87% | 47 sec |
| Sell at 3¢ | 2072 | 3% | -$7,888.22 | -87% | 49 sec |
| Sell at 5¢ | 1398 | 2% | -$7,759.60 | -86% | 63 sec |
| Sell at 10¢ | 845 | 1% | -$7,477.35 | -83% | 65 sec |
| Sell at 25¢ | 458 | 1% | -$6,900.32 | -77% | 80 sec |
| Sell at 50¢ | 293 | 0% | -$6,242.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3998 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24284 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18470 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27889 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4983 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4967 | 17 | 5% | 2% | -55% | -89% | -88% |
| SOL | 4962 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4955 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4953 | 23 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4947 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4920 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4917 | 20 | 5% | 2% | -46% | -86% | -86% |
| XRP | 4917 | 17 | 4% | 2% | -56% | -88% | -88% |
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
| UP (bought YES) | 37993 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36661 | 132 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6268 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6901 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10813 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14039 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6485 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18094 | 77 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20405 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,278 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 3:14:55 PM | HYPE | DOWN | 4 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:55 PM | DOGE | DOWN | 4 sec | -0.025% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:23 PM | NEAR | DOWN | 36 sec | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:14:23 PM | SOL | UP | 36 sec | -0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:23 PM | XRP | UP | 36 sec | -0.103% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:07 PM | BNB | UP | 53 sec | -0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:13:27 PM | BTC | UP | 1.6 min | -0.286% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:11:12 PM | ZEC | DOWN | 3.8 min | +1.407% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 2:59:54 PM | ZEC | UP | 6 sec | -0.347% | 0¢ | ❌ Lost | $0.00 |
| 12/6 2:59:18 PM | NEAR | UP | 42 sec | -0.299% | 0¢ | ❌ Lost | $0.00 |
| 12/6 2:59:02 PM | ETH | UP | 58 sec | -0.147% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 2:58:45 PM | BTC | UP | 74 sec | -0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 2:58:45 PM | BNB | UP | 74 sec | -0.152% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 2:57:18 PM | DOGE | UP | 2.7 min | -0.351% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 2:57:02 PM | XRP | UP | 3.0 min | -0.361% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 2:56:46 PM | SOL | UP | 3.2 min | -0.395% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 2:55:39 PM | ZEC | DOWN | 4.3 min | +0.918% | 100¢ | ✅ Won | $13.85 |
| 12/6 2:53:58 PM | HYPE | DOWN | 6.0 min | +0.593% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 11:44:47 AM | XRP | DOWN | 12 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:44:15 AM | DOGE | DOWN | 44 sec | +0.063% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:44:15 AM | SOL | UP | 44 sec | -0.193% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:42:38 AM | BTC | DOWN | 2.4 min | +0.323% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:42:06 AM | NEAR | DOWN | 2.9 min | +0.368% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:41:01 AM | HYPE | DOWN | 4.0 min | +0.596% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:41:01 AM | BNB | DOWN | 4.0 min | +0.364% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:40:41 AM | ETH | DOWN | 4.3 min | +0.409% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:39:55 AM | ZEC | DOWN | 5.1 min | +0.889% | 2¢ | ❌ Lost | -$0.15 |
| 12/6 11:29:24 AM | XRP | UP | 35 sec | -0.233% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:29:08 AM | DOGE | UP | 52 sec | -0.226% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:29:08 AM | SOL | UP | 52 sec | -0.202% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
