# 15-Minute 1¢ Study

*Updated Fri Dec 4, 4:54 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5325 finished bets | 1% | $206.65 | +36% | +3.88¢ | $89.75 / $116.90 |

*Expect about **79 buys a day** (~$11.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5044 | $95.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 9930 | $10.55 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5325 | -$52.10 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73236 | 73185 | 269 (0%) | 1.07% | -$5,087.00 (-57%) | Hold to the close: -$5,087.00 (-57%) |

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
| Volatility model | 43099 | 4.6% | 0.4% (173) | -664% | ❌ Worse |
| Momentum model | 43099 | 4.5% | 0.4% (173) | -687% | ❌ Worse |
| Mean-reversion model | 43099 | 7.9% | 0.4% (173) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43099 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9930 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5325 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3083 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8261 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5044 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3289 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17686 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12333 | 97 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8186 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43311 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17459 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12415 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73185 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,087.00 | -57% | — |
| Sell at 2¢ | 3011 | 4% | -$7,748.14 | -88% | 47 sec |
| Sell at 3¢ | 2032 | 3% | -$7,738.52 | -87% | 49 sec |
| Sell at 5¢ | 1373 | 2% | -$7,610.55 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,325.15 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,764.81 | -76% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,117.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3893 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23719 | 119 | 7% | 3% | -51% | -86% | -86% |
| 1–2 min | 18139 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27421 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4851 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4832 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4827 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4819 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4818 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4812 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4787 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4784 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4781 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2565 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2556 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2508 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2276 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2238 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2172 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2155 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2136 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2107 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2063 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1718 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1605 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1229 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 600 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 562 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 550 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 544 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 129 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37224 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35961 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6229 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6844 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10700 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13674 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5849 | 26 | 7% | 3% | -53% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18450 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,112 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 4:44:49 AM | 2YRRATE | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:44:31 AM | NEAR | DOWN | 28 sec | -0.086% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:44:15 AM | USDCAD | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:44:15 AM | NATGAS | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:44:15 AM | HYPE | DOWN | 44 sec | +0.268% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:44:15 AM | XRP | DOWN | 44 sec | +0.122% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:43:59 AM | BTC | DOWN | 60 sec | +0.278% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:43:41 AM | WTI | UP | 78 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:43:20 AM | SILVER | DOWN | 1.7 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:43:20 AM | ZEC | DOWN | 1.7 min | +0.482% | 4¢ | ❌ Lost | -$0.15 |
| 12/4 4:43:04 AM | BNB | DOWN | 1.9 min | +0.267% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:43:04 AM | GOLD | DOWN | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:42:48 AM | ETH | DOWN | 2.2 min | +0.301% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:42:48 AM | PALLADIUM | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:42:48 AM | BRENT | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:42:15 AM | USDJPY | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:41:59 AM | SOL | DOWN | 3.0 min | +0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:41:43 AM | DOGE | DOWN | 3.3 min | +0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:41:08 AM | PLATINUM | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:40:52 AM | EURUSD | DOWN | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:40:52 AM | COPPER | DOWN | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:39:30 AM | GBPUSD | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | BNB | UP | 24 sec | -0.193% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | PLATINUM | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | PALLADIUM | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | ZEC | UP | 24 sec | -0.473% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:29:36 AM | 2YRRATE | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:16 AM | 5YRRATE | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:16 AM | SOL | UP | 44 sec | -0.236% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:29:16 AM | HYPE | UP | 44 sec | -0.246% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
