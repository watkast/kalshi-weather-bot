# 15-Minute 1¢ Study

*Updated Thu Dec 24, 12:24 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6328 finished bets | 1% | $184.90 | +27% | +2.92¢ | $80.30 / $104.60 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6014 | $107.20 | +17% |
| Volatility model ≥ 2%, hold to the close | 11913 | -$38.30 | -3% |
| Momentum model ≥ 2%, hold to the close | 9881 | -$78.05 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90580 | 90491 | 340 (0%) | 1.07% | -$6,156.40 (-56%) | Hold to the close: -$6,156.40 (-56%) |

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
| Volatility model | 52436 | 4.5% | 0.4% (217) | -636% | ❌ Worse |
| Momentum model | 52436 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52436 | 7.9% | 0.4% (217) | -778% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52436 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11913 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6328 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3663 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9881 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6014 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3908 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21634 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15078 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9958 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52694 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21583 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16214 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90491 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,156.40 | -56% | — |
| Sell at 2¢ | 3854 | 4% | -$9,508.36 | -87% | 47 sec |
| Sell at 3¢ | 2576 | 3% | -$9,505.76 | -87% | 49 sec |
| Sell at 5¢ | 1713 | 2% | -$9,368.95 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$9,021.51 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,326.66 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,518.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5183 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29584 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22008 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33701 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5888 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5882 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5872 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5867 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5862 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5861 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5827 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5822 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5813 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3117 | 11 | 4% | 2% | -56% | -78% | -80% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2726 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2695 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2621 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2602 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2245 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2107 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1747 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 485 | 1 | 1% | 0% | -81% | -80% | -80% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45758 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44733 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7041 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7924 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12729 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17124 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7815 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21799 | 106 | 4% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,326 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 12:14:05 PM | GBPUSD | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 12:12:55 PM | XRP | UP | 2.1 min | -0.399% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 12:12:18 PM | DOGE | UP | 2.7 min | -0.447% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 12:12:18 PM | ZEC | UP | 2.7 min | -0.612% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 12:11:46 PM | SOL | UP | 3.2 min | -0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 12:11:09 PM | BNB | UP | 3.9 min | -0.378% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 12:11:09 PM | ETH | UP | 3.9 min | -0.401% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 12:10:53 PM | NEAR | UP | 4.1 min | -0.700% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 12:10:21 PM | BTC | UP | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:57 AM | AUDUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:57 AM | ETH | DOWN | 2 sec | +0.012% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:59:57 AM | EURUSD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:57 AM | USDCAD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:57 AM | XRP | UP | 2 sec | +0.025% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:59:37 AM | BTC | DOWN | 23 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:59:37 AM | DOGE | UP | 23 sec | -0.121% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:21 AM | 30YRRATE | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:21 AM | BRENT | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:21 AM | HYPE | DOWN | 39 sec | +0.091% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:21 AM | ZEC | DOWN | 39 sec | +0.286% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:59:05 AM | BNB | DOWN | 55 sec | +0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:59:05 AM | GBPUSD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:59:05 AM | NEAR | DOWN | 55 sec | +0.283% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:58:30 AM | SOL | UP | 89 sec | -0.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:58:14 AM | NATGAS | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:57:58 AM | USDMXN | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:57:42 AM | USDJPY | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:57:42 AM | WTI | DOWN | 2.3 min | — | 3¢ | ❌ Lost | $0.00 |
| 12/24 11:44:51 AM | USDMXN | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:44:34 AM | GOLD | UP | 25 sec | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
