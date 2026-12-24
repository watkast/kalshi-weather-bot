# 15-Minute 1¢ Study

*Updated Thu Dec 24, 6:37 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6325 finished bets | 1% | $185.20 | +27% | +2.93¢ | $80.60 / $104.60 |

*Expect about **72 buys a day** (~$10.87/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6009 | $107.65 | +17% |
| Volatility model ≥ 2%, hold to the close | 11895 | -$35.90 | -3% |
| Momentum model ≥ 2%, hold to the close | 9872 | -$77.00 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90369 | 90280 | 340 (0%) | 1.07% | -$6,130.15 (-56%) | Hold to the close: -$6,130.15 (-56%) |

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
| Volatility model | 52340 | 4.5% | 0.4% (217) | -635% | ❌ Worse |
| Momentum model | 52340 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52340 | 7.9% | 0.4% (217) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52340 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11895 | 98 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6325 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3661 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9872 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6009 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3905 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21597 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15053 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9943 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52597 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21525 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16158 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90280 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,130.15 | -56% | — |
| Sell at 2¢ | 3844 | 4% | -$9,484.71 | -87% | 47 sec |
| Sell at 3¢ | 2572 | 3% | -$9,481.07 | -87% | 49 sec |
| Sell at 5¢ | 1710 | 2% | -$9,344.65 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$8,995.26 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,300.41 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,492.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5155 | 21 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 29525 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 21964 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33621 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5878 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5872 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5861 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5856 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5851 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5850 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5816 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5811 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5802 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3112 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3109 | 11 | 4% | 1% | -56% | -79% | -80% |
| SILVER | 3042 | 12 | 6% | 2% | -52% | -84% | -84% |
| PLATINUM | 2773 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2720 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2686 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2626 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2617 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2594 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2529 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2238 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2100 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1740 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 790 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 768 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 753 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 683 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 478 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45620 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44660 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7033 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7912 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12717 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17093 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7782 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21049 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,330 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 6:29:42 AM | EURUSD | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:29:27 AM | PLATINUM | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:29:27 AM | WTI | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:29:11 AM | BRENT | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:29:11 AM | NATGAS | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:29:11 AM | NEAR | UP | 48 sec | -0.257% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:28:55 AM | ETH | DOWN | 64 sec | +0.114% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:28:39 AM | BTC | DOWN | 80 sec | +0.185% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:28:23 AM | SOL | DOWN | 1.6 min | +0.156% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:28:04 AM | AUDUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:28:04 AM | DOGE | DOWN | 1.9 min | +0.213% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:28:04 AM | XRP | DOWN | 1.9 min | +0.177% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:27:48 AM | SILVER | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:27:32 AM | BNB | DOWN | 2.5 min | +0.149% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:25:54 AM | HYPE | DOWN | 4.1 min | +0.434% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:25:23 AM | COPPER | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:25:23 AM | GBPUSD | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:25:07 AM | USDCAD | UP | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:23:24 AM | ZEC | DOWN | 6.6 min | +1.355% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:14:47 AM | GBPUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:14:47 AM | SILVER | DOWN | 12 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:14:23 AM | BNB | UP | 37 sec | -0.075% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:14:23 AM | ETH | UP | 37 sec | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:14:23 AM | PALLADIUM | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:14:07 AM | COPPER | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:13:51 AM | EURUSD | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:13:51 AM | HYPE | UP | 69 sec | -0.216% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:13:51 AM | SOL | UP | 69 sec | -0.171% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:13:20 AM | 2YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:13:20 AM | BTC | DOWN | 1.7 min | +0.177% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
