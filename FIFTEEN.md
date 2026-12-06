# 15-Minute 1¢ Study

*Updated Sun Dec 6, 3:55 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| Volatility model ≥ 2%, hold to the close | 10118 | $1.15 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5403 | -$47.00 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74727 | 74675 | 274 (0%) | 1.07% | -$5,185.30 (-57%) | Hold to the close: -$5,185.30 (-57%) |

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
| Volatility model | 44327 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44327 | 4.4% | 0.4% (178) | -676% | ❌ Worse |
| Mean-reversion model | 44327 | 7.9% | 0.4% (178) | -796% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44327 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10118 | 86 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5403 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3117 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8435 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5140 | 46 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3338 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18181 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12655 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8372 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44539 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12521 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74675 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,185.30 | -57% | — |
| Sell at 2¢ | 3101 | 4% | -$7,893.04 | -87% | 47 sec |
| Sell at 3¢ | 2075 | 3% | -$7,890.05 | -87% | 49 sec |
| Sell at 5¢ | 1398 | 2% | -$7,762.60 | -86% | 63 sec |
| Sell at 10¢ | 845 | 1% | -$7,480.35 | -83% | 65 sec |
| Sell at 25¢ | 458 | 1% | -$6,903.32 | -77% | 80 sec |
| Sell at 50¢ | 293 | 0% | -$6,245.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4006 | 19 | 11% | 4% | -55% | -82% | -83% |
| 2–5 min | 24292 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18473 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27891 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4985 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4969 | 17 | 5% | 2% | -55% | -89% | -88% |
| SOL | 4964 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4957 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4955 | 23 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4949 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4922 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4919 | 20 | 5% | 2% | -46% | -86% | -86% |
| XRP | 4919 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2590 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2185 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2129 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1620 | 1 | 2% | 1% | -94% | -96% | -96% |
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
| UP (bought YES) | 38012 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36663 | 132 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6268 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6901 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10813 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14047 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6495 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18115 | 77 | 4% | 2% | -50% | -86% | -86% |
| Evening (6pm–12am) | 20405 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,286 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 3:55:09 PM | NEAR | UP | 4.8 min | -0.830% | — | In play | — |
| 12/6 3:43:49 PM | GBPUSD | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 3:43:14 PM | USDCAD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 3:41:18 PM | BTC | UP | 3.7 min | -0.781% | 4¢ | ❌ Lost | -$0.15 |
| 12/6 3:39:20 PM | BNB | UP | 5.7 min | -1.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:39:20 PM | ZEC | UP | 5.7 min | -1.717% | 2¢ | ❌ Lost | -$0.15 |
| 12/6 3:39:20 PM | DOGE | UP | 5.7 min | -1.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:39:20 PM | ETH | UP | 5.7 min | -0.814% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 3:39:20 PM | SOL | UP | 5.7 min | -0.909% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:39:20 PM | XRP | UP | 5.7 min | -0.793% | 4¢ | ❌ Lost | -$0.15 |
| 12/6 3:38:46 PM | NEAR | UP | 6.2 min | -1.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:38:30 PM | HYPE | UP | 6.5 min | -0.976% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:29:55 PM | GBPUSD | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 3:29:20 PM | ZEC | DOWN | 40 sec | +0.262% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:28:13 PM | NEAR | UP | 1.8 min | -0.449% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 3:27:57 PM | HYPE | UP | 2.0 min | -0.635% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:27:57 PM | XRP | UP | 2.0 min | -0.324% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:27:24 PM | SOL | UP | 2.6 min | -0.389% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:27:06 PM | BTC | UP | 2.9 min | -0.340% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:27:06 PM | ETH | UP | 2.9 min | -0.298% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:26:50 PM | BNB | UP | 3.1 min | -0.295% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:26:50 PM | DOGE | UP | 3.1 min | -0.403% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:14:55 PM | HYPE | DOWN | 4 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:55 PM | DOGE | DOWN | 4 sec | -0.025% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:23 PM | NEAR | DOWN | 36 sec | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 3:14:23 PM | SOL | UP | 36 sec | -0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:23 PM | XRP | UP | 36 sec | -0.103% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:14:07 PM | BNB | UP | 53 sec | -0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:13:27 PM | BTC | UP | 1.6 min | -0.286% | 0¢ | ❌ Lost | $0.00 |
| 12/6 3:11:12 PM | ZEC | DOWN | 3.8 min | +1.407% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
