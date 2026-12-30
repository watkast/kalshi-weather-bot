# 15-Minute 1¢ Study

*Updated Wed Dec 30, 10:21 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6815 finished bets | 1% | $145.65 | +20% | +2.14¢ | $109.60 / $36.05 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6431 | $64.15 | +9% |
| Momentum model ≥ 2%, hold to the close | 10569 | -$114.50 | -10% |
| Volatility model ≥ 2%, hold to the close | 12831 | -$119.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96924 | 96835 | 366 (0%) | 1.07% | -$6,532.50 (-56%) | Hold to the close: -$6,532.50 (-56%) |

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
| Volatility model | 56506 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56506 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56506 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56506 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12831 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6815 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3949 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10569 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6431 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4179 | 35 | +22% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23339 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16304 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10762 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56765 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22865 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17205 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96835 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 366 | 0% | -$6,532.50 | -56% | — |
| Sell at 2¢ | 4198 | 4% | -$10,117.02 | -87% | 47 sec |
| Sell at 3¢ | 2818 | 3% | -$10,095.48 | -87% | 49 sec |
| Sell at 5¢ | 1869 | 2% | -$9,923.65 | -85% | 63 sec |
| Sell at 10¢ | 1103 | 1% | -$9,525.57 | -82% | 66 sec |
| Sell at 25¢ | 598 | 1% | -$8,781.12 | -75% | 81 sec |
| Sell at 50¢ | 379 | 0% | -$7,908.25 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5734 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31841 | 161 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23339 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35905 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6338 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6332 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6328 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6318 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6315 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6311 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6280 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6275 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6268 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3326 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3261 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3198 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2928 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2863 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2838 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2780 | 12 | 3% | 1% | -60% | -78% | -78% |
| USDJPY | 2760 | 9 | 2% | 1% | -70% | -92% | -92% |
| COPPER | 2759 | 7 | 2% | 1% | -76% | -83% | -83% |
| PALLADIUM | 2671 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2395 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2254 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1942 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 832 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 801 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 797 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 716 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 593 | 2 | 2% | 1% | -69% | -81% | -81% |
| INX | 356 | 1 | 3% | 1% | -74% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48983 | 201 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47852 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7579 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8568 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13797 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18585 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8174 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22553 | 103 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,596 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 10:14:49 AM | AUDUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:49 AM | BTC | DOWN | 10 sec | +0.032% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:14:33 AM | 30YRRATE | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:33 AM | 5YRRATE | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:33 AM | BRENT | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:33 AM | DOGE | UP | 26 sec | -0.058% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:14:33 AM | NATGAS | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:17 AM | HYPE | UP | 42 sec | -0.077% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:03 AM | NEAR | DOWN | 57 sec | +0.336% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:14:03 AM | PALLADIUM | DOWN | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:14:03 AM | ZEC | DOWN | 57 sec | +0.276% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:13:45 AM | ETH | UP | 74 sec | -0.120% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:13:45 AM | USDJPY | UP | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:13:45 AM | XRP | UP | 74 sec | -0.147% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:13:13 AM | SILVER | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:13:13 AM | SOL | UP | 1.8 min | -0.193% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:12:57 AM | 10YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:12:57 AM | BNB | UP | 2.0 min | -0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:12:57 AM | PLATINUM | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:12:57 AM | WTI | UP | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:10:23 AM | USDMXN | UP | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:59:49 AM | USDJPY | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:59:49 AM | ZEC | UP | 11 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:59:34 AM | GBPUSD | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:59:34 AM | SILVER | UP | 25 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:59:34 AM | XRP | UP | 25 sec | -0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:59:16 AM | BTC | UP | 43 sec | -0.141% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:59:16 AM | DOGE | UP | 43 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:59:16 AM | HYPE | DOWN | 43 sec | +0.127% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 9:59:00 AM | BNB | UP | 59 sec | -0.126% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
