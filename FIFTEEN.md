# 15-Minute 1¢ Study

*Updated Thu Dec 24, 7:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| Volatility model ≥ 2%, hold to the close | 11898 | -$36.35 | -3% |
| Momentum model ≥ 2%, hold to the close | 9874 | -$77.30 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90408 | 90319 | 340 (0%) | 1.07% | -$6,134.80 (-56%) | Hold to the close: -$6,134.80 (-56%) |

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
| Volatility model | 52357 | 4.5% | 0.4% (217) | -635% | ❌ Worse |
| Momentum model | 52357 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52357 | 7.9% | 0.4% (217) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52357 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11898 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6325 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3661 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9874 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6009 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3905 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21601 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15055 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9945 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52614 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21535 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16170 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90319 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,134.80 | -56% | — |
| Sell at 2¢ | 3846 | 4% | -$9,488.84 | -87% | 47 sec |
| Sell at 3¢ | 2573 | 3% | -$9,485.33 | -87% | 49 sec |
| Sell at 5¢ | 1711 | 2% | -$9,348.65 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$8,999.91 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,305.06 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,496.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5156 | 21 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 29533 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 21973 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33642 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5880 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5873 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5863 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5858 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5853 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5852 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5818 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5813 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5804 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3114 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3110 | 11 | 4% | 2% | -56% | -78% | -80% |
| SILVER | 3042 | 12 | 6% | 2% | -52% | -84% | -84% |
| PLATINUM | 2775 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2721 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2688 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2628 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2617 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2596 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2529 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2239 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2102 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1741 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 791 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 770 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 754 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 683 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 480 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45644 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44675 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7034 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7917 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12721 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17099 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7783 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21088 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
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
| 12/24 6:59:44 AM | 10YRRATE | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:59:44 AM | COPPER | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:59:28 AM | 30YRRATE | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:59:28 AM | DOGE | DOWN | 32 sec | +0.082% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:59:28 AM | GOLD | UP | 32 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:59:28 AM | NEAR | UP | 32 sec | -0.170% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:59:28 AM | XRP | DOWN | 32 sec | +0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:59:02 AM | BNB | UP | 57 sec | -0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:59:02 AM | BTC | UP | 57 sec | -0.156% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:58:17 AM | EURUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:58:17 AM | GBPUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:58:17 AM | USDMXN | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:57:59 AM | NATGAS | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:57:27 AM | HYPE | UP | 2.5 min | -0.307% | 2¢ | ❌ Lost | -$0.15 |
| 12/24 6:57:11 AM | USDCAD | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:56:54 AM | ETH | UP | 3.1 min | -0.281% | 2¢ | ❌ Lost | -$0.15 |
| 12/24 6:56:22 AM | AUDUSD | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:55:50 AM | SOL | UP | 4.2 min | -0.375% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:54:13 AM | PLATINUM | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:49 AM | BRENT | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:49 AM | COPPER | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | 5YRRATE | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | BNB | UP | 27 sec | -0.108% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:44:33 AM | BTC | DOWN | 27 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/24 6:44:33 AM | DOGE | UP | 27 sec | -0.080% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | GBPUSD | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | PLATINUM | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | USDCAD | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | USDMXN | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 6:44:33 AM | ZEC | UP | 27 sec | -0.097% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
