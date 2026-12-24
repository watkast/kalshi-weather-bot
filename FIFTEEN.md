# 15-Minute 1¢ Study

*Updated Thu Dec 24, 3:36 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6314 finished bets | 1% | $186.25 | +27% | +2.95¢ | $80.90 / $105.35 |

*Expect about **72 buys a day** (~$10.87/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5995 | $108.85 | +17% |
| Volatility model ≥ 2%, hold to the close | 11872 | -$33.35 | -2% |
| Momentum model ≥ 2%, hold to the close | 9851 | -$75.20 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90135 | 90046 | 340 (0%) | 1.07% | -$6,103.30 (-56%) | Hold to the close: -$6,103.30 (-56%) |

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
| Volatility model | 52239 | 4.5% | 0.4% (217) | -634% | ❌ Worse |
| Momentum model | 52239 | 4.4% | 0.4% (217) | -659% | ❌ Worse |
| Mean-reversion model | 52239 | 7.9% | 0.4% (217) | -775% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52239 | 217 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11872 | 98 | -2% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6314 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3654 | 39 | +60% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9851 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5995 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3896 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21559 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15022 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9921 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52496 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21462 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16088 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90046 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,103.30 | -56% | — |
| Sell at 2¢ | 3832 | 4% | -$9,460.98 | -87% | 47 sec |
| Sell at 3¢ | 2563 | 3% | -$9,457.73 | -87% | 49 sec |
| Sell at 5¢ | 1703 | 2% | -$9,322.35 | -86% | 63 sec |
| Sell at 10¢ | 1016 | 1% | -$8,972.34 | -83% | 65 sec |
| Sell at 25¢ | 553 | 1% | -$8,276.87 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,465.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5145 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29454 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21903 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33529 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5867 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5860 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5851 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5844 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5839 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5838 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5804 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5802 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5791 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3103 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3099 | 11 | 4% | 1% | -55% | -78% | -80% |
| SILVER | 3034 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2766 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2711 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2678 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2618 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2611 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2587 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2524 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2229 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2092 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1731 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 784 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 470 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45508 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44538 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7021 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7893 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12689 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17057 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7776 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22548 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,342 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 3:29:42 AM | COPPER | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:29:42 AM | DOGE | UP | 17 sec | -0.058% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:29:42 AM | NEAR | UP | 17 sec | -0.110% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:29:42 AM | XRP | UP | 17 sec | -0.076% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:29:42 AM | ZEC | UP | 17 sec | -0.190% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:29:26 AM | BTC | DOWN | 34 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:29:26 AM | SOL | UP | 34 sec | -0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:29:08 AM | AUDUSD | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:29:08 AM | PALLADIUM | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:29:08 AM | USDCAD | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:29:08 AM | USDJPY | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:28:52 AM | ETH | UP | 67 sec | -0.107% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:28:52 AM | WTI | DOWN | 67 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:28:36 AM | HYPE | DOWN | 83 sec | +0.116% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:28:36 AM | SILVER | UP | 83 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:28:20 AM | BNB | UP | 1.7 min | -0.162% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:28:20 AM | GOLD | UP | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:27:15 AM | BRENT | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:14:49 AM | USDCAD | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:14:33 AM | 30YRRATE | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:14:33 AM | BTC | DOWN | 27 sec | +0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:14:33 AM | XRP | DOWN | 27 sec | +0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:14:11 AM | GOLD | UP | 48 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:14:11 AM | SOL | DOWN | 48 sec | +0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:13:55 AM | BRENT | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:13:55 AM | HYPE | UP | 64 sec | -0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:13:39 AM | ETH | UP | 80 sec | -0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:13:39 AM | NATGAS | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:13:39 AM | PALLADIUM | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:13:23 AM | BNB | UP | 1.6 min | -0.158% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
