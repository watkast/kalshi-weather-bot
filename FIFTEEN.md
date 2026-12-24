# 15-Minute 1¢ Study

*Updated Thu Dec 24, 5:54 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6322 finished bets | 1% | $185.50 | +27% | +2.93¢ | $80.75 / $104.75 |

*Expect about **72 buys a day** (~$10.87/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6001 | $108.40 | +17% |
| Volatility model ≥ 2%, hold to the close | 11890 | -$35.45 | -3% |
| Momentum model ≥ 2%, hold to the close | 9864 | -$76.25 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90305 | 90216 | 340 (0%) | 1.07% | -$6,122.65 (-56%) | Hold to the close: -$6,122.65 (-56%) |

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
| Volatility model | 52314 | 4.5% | 0.4% (217) | -635% | ❌ Worse |
| Momentum model | 52314 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52314 | 7.9% | 0.4% (217) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52314 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11890 | 98 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6322 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3659 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9864 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6001 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3900 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21591 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15048 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9940 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52571 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21506 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16139 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90216 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,122.65 | -56% | — |
| Sell at 2¢ | 3840 | 4% | -$9,478.25 | -87% | 47 sec |
| Sell at 3¢ | 2568 | 3% | -$9,475.13 | -87% | 49 sec |
| Sell at 5¢ | 1706 | 2% | -$9,339.75 | -86% | 63 sec |
| Sell at 10¢ | 1018 | 1% | -$8,989.07 | -83% | 66 sec |
| Sell at 25¢ | 554 | 1% | -$8,292.91 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,484.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5151 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29505 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21946 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33599 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5875 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5869 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5858 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5853 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5848 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5847 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5813 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5808 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5800 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3110 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3106 | 11 | 4% | 1% | -55% | -79% | -80% |
| SILVER | 3039 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2771 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2717 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2683 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2623 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2616 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2592 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2528 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2235 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2099 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1737 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 788 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 767 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 751 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 682 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 476 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45593 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44623 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7031 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7909 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12706 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17085 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7780 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22718 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,334 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 5:44:45 AM | BNB | DOWN | 15 sec | +0.037% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:44:45 AM | BRENT | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:44:45 AM | COPPER | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:44:45 AM | DOGE | DOWN | 15 sec | +0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:44:45 AM | GBPUSD | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:44:45 AM | NEAR | UP | 15 sec | -0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:44:45 AM | PLATINUM | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:44:45 AM | SOL | UP | 15 sec | -0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:44:45 AM | XRP | UP | 15 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:44:03 AM | GOLD | DOWN | 56 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 5:44:03 AM | WTI | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:44:03 AM | ZEC | UP | 56 sec | -0.396% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:43:31 AM | PALLADIUM | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:43:15 AM | AUDUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:43:15 AM | ETH | DOWN | 1.8 min | +0.143% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:43:15 AM | HYPE | DOWN | 1.8 min | +0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:42:42 AM | SILVER | DOWN | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 5:42:10 AM | BTC | DOWN | 2.8 min | +0.258% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 5:40:14 AM | USDMXN | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:29:51 AM | USDMXN | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:29:35 AM | BNB | DOWN | 24 sec | +0.006% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:29:35 AM | SOL | UP | 24 sec | -0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 5:29:35 AM | USDCAD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:29:19 AM | ETH | DOWN | 41 sec | +0.056% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:29:19 AM | NEAR | UP | 41 sec | -0.239% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:29:19 AM | ZEC | UP | 41 sec | -0.264% | 0¢ | ❌ Lost | $0.00 |
| 12/24 5:29:01 AM | HYPE | DOWN | 59 sec | +0.142% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:28:45 AM | EURUSD | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:28:29 AM | 5YRRATE | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 5:28:14 AM | BTC | DOWN | 1.8 min | +0.184% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
