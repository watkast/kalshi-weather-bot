# 15-Minute 1¢ Study

*Updated Tue Dec 1, 11:08 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5278 finished bets | 1% | $211.90 | +37% | +4.01¢ | $92.90 / $119.00 |

*Expect about **81 buys a day** (~$12.19/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4996 | $100.50 | +19% |
| Volatility model ≥ 2%, hold to the close | 9819 | $9.90 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5278 | -$46.85 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72115 | 72078 | 266 (0%) | 1.07% | -$4,990.40 (-57%) | Hold to the close: -$4,990.40 (-57%) |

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
| Volatility model | 42627 | 4.6% | 0.4% (172) | -665% | ❌ Worse |
| Momentum model | 42627 | 4.5% | 0.4% (172) | -688% | ❌ Worse |
| Mean-reversion model | 42627 | 7.9% | 0.4% (172) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42627 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9819 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5278 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3063 | 34 | +66% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8169 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4996 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3266 | 30 | +33% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17482 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12193 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8089 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42839 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17136 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12103 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72078 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 266 | 0% | -$4,990.40 | -57% | — |
| Sell at 2¢ | 2966 | 4% | -$7,621.24 | -87% | 47 sec |
| Sell at 3¢ | 1999 | 3% | -$7,612.79 | -87% | 49 sec |
| Sell at 5¢ | 1349 | 2% | -$7,487.55 | -86% | 63 sec |
| Sell at 10¢ | 825 | 1% | -$7,199.65 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,646.83 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,013.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3791 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23357 | 119 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 17883 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27034 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4797 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4781 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4775 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4766 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4766 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4759 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4736 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4731 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4728 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2524 | 9 | 5% | 2% | -56% | -83% | -84% |
| WTI | 2511 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2469 | 10 | 5% | 2% | -51% | -83% | -83% |
| PLATINUM | 2234 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2195 | 7 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2135 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2118 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2093 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2071 | 10 | 3% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2024 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1674 | 7 | 2% | 1% | -61% | -90% | -90% |
| USDCAD | 1561 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1185 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 576 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 541 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 533 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 526 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 108 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36646 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35432 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6194 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6805 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10626 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13508 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5691 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17439 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19932 | 55 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,160 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 10:59:59 PM | AUDUSD | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:59:59 PM | PLATINUM | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:59:43 PM | SILVER | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:59:12 PM | USDJPY | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:58:21 PM | DOGE | UP | 1.6 min | -0.119% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:58:21 PM | EURUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:57:28 PM | ZEC | UP | 2.5 min | -0.434% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:57:28 PM | BNB | UP | 2.5 min | -0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:57:28 PM | SOL | UP | 2.5 min | -0.222% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:57:12 PM | BTC | UP | 2.8 min | -0.263% | 0¢ | ❌ Lost | $0.00 |
| 12/1 10:57:12 PM | NATGAS | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:56:56 PM | SILVER | UP | 3.1 min | — | 100¢ | ✅ Won | $13.85 |
| 12/1 10:56:56 PM | PALLADIUM | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 10:56:56 PM | XRP | UP | 3.1 min | -0.190% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:56:37 PM | HYPE | UP | 3.4 min | -0.403% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:56:05 PM | GOLD | UP | 3.9 min | — | 99¢ | ✅ Won | $13.85 |
| 12/1 10:53:33 PM | NEAR | UP | 6.4 min | -0.764% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 10:53:10 PM | ETH | UP | 6.8 min | -0.315% | 2¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:33 AM | BNB | DOWN | 26 sec | -0.005% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:33 AM | WTI | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:17 AM | SILVER | DOWN | 43 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:01 AM | DOGE | DOWN | 59 sec | +0.024% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:01 AM | EURUSD | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:01 AM | BTC | DOWN | 59 sec | +0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 5:14:01 AM | XRP | DOWN | 59 sec | +0.052% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:13:45 AM | GBPUSD | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:13:45 AM | USDMXN | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:13:45 AM | GOLD | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:13:29 AM | PALLADIUM | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 5:13:13 AM | NEAR | DOWN | 1.8 min | +0.171% | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
