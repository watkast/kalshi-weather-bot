# 15-Minute 1¢ Study

*Updated Mon Dec 28, 3:30 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6687 finished bets | 1% | $144.10 | +20% | +2.15¢ | $102.50 / $41.60 |

*Expect about **73 buys a day** (~$11.01/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6312 | $75.40 | +11% |
| Volatility model ≥ 2%, hold to the close | 12576 | -$104.25 | -7% |
| Momentum model ≥ 2%, hold to the close | 10363 | -$105.85 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94010 | 93905 | 352 (0%) | 1.07% | -$6,372.55 (-56%) | Hold to the close: -$6,372.55 (-56%) |

*In play or awaiting result: 22. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 55199 | 4.5% | 0.4% (224) | -641% | ❌ Worse |
| Momentum model | 55199 | 4.4% | 0.4% (224) | -665% | ❌ Worse |
| Mean-reversion model | 55199 | 7.9% | 0.4% (224) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55199 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12576 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6687 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3868 | 39 | +50% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10363 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6312 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4104 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22819 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15929 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10525 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55458 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22009 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16438 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93905 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 352 | 0% | -$6,372.55 | -56% | — |
| Sell at 2¢ | 4045 | 4% | -$9,800.85 | -87% | 47 sec |
| Sell at 3¢ | 2714 | 3% | -$9,794.09 | -87% | 49 sec |
| Sell at 5¢ | 1796 | 2% | -$9,657.15 | -85% | 63 sec |
| Sell at 10¢ | 1063 | 1% | -$9,306.02 | -82% | 66 sec |
| Sell at 25¢ | 578 | 1% | -$8,575.37 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,738.55 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5454 | 22 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 30838 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22758 | 84 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34840 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6192 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6188 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6180 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6170 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6169 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6169 | 25 | 5% | 2% | -47% | -87% | -87% |
| XRP | 6136 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6130 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6124 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3220 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3154 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3083 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2809 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2767 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2735 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2671 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2665 | 7 | 2% | 1% | -75% | -82% | -83% |
| USDJPY | 2658 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2566 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2282 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2144 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1841 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 517 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47458 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46447 | 159 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7427 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8378 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13463 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18088 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8040 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23519 | 68 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,659 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 3:29:40 AM | BTC | UP | 19 sec | -0.046% | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:29:40 AM | COPPER | UP | 19 sec | — | 0¢ | In play | — |
| 12/28 3:29:40 AM | USDMXN | DOWN | 19 sec | — | 0¢ | In play | — |
| 12/28 3:29:26 AM | NEAR | UP | 33 sec | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:29:26 AM | SILVER | UP | 33 sec | — | 0¢ | In play | — |
| 12/28 3:29:09 AM | SOL | UP | 50 sec | -0.069% | 0¢ | In play | — |
| 12/28 3:28:53 AM | PLATINUM | UP | 66 sec | — | 0¢ | In play | — |
| 12/28 3:28:37 AM | BNB | DOWN | 82 sec | +0.000% | 0¢ | In play | — |
| 12/28 3:28:37 AM | PALLADIUM | UP | 82 sec | — | 0¢ | In play | — |
| 12/28 3:28:21 AM | XRP | DOWN | 1.6 min | +0.104% | 1¢ | In play | — |
| 12/28 3:28:04 AM | AUDUSD | DOWN | 1.9 min | — | 38¢ | In play | — |
| 12/28 3:28:04 AM | ETH | DOWN | 1.9 min | +0.096% | 1¢ | In play | — |
| 12/28 3:28:04 AM | ZEC | DOWN | 1.9 min | +0.150% | 1¢ | In play | — |
| 12/28 3:27:15 AM | HYPE | UP | 2.7 min | -0.228% | 1¢ | In play | — |
| 12/28 3:26:10 AM | USDCAD | UP | 3.8 min | — | 0¢ | In play | — |
| 12/28 3:25:37 AM | USDJPY | UP | 4.4 min | — | 0¢ | In play | — |
| 12/28 3:25:05 AM | EURUSD | DOWN | 4.9 min | — | 0¢ | In play | — |
| 12/28 3:25:05 AM | GBPUSD | DOWN | 4.9 min | — | 0¢ | In play | — |
| 12/28 3:22:49 AM | DOGE | DOWN | 7.2 min | +0.377% | 3¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:50 AM | AUDUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:50 AM | PALLADIUM | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:50 AM | USDCAD | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:35 AM | BNB | UP | 24 sec | -0.079% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:35 AM | PLATINUM | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:14 AM | DOGE | UP | 45 sec | -0.083% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:14 AM | GBPUSD | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:14 AM | SOL | UP | 45 sec | -0.048% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:13:58 AM | BTC | UP | 61 sec | -0.076% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:12:50 AM | ETH | UP | 2.2 min | -0.158% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:12:50 AM | HYPE | UP | 2.2 min | -0.267% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
