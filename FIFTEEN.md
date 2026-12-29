# 15-Minute 1¢ Study

*Updated Tue Dec 29, 5:23 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6737 finished bets | 1% | $153.15 | +21% | +2.27¢ | $113.80 / $39.35 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6364 | $70.45 | +10% |
| Momentum model ≥ 2%, hold to the close | 10456 | -$102.20 | -9% |
| Volatility model ≥ 2%, hold to the close | 12685 | -$103.30 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95192 | 95103 | 358 (0%) | 1.07% | -$6,436.90 (-56%) | Hold to the close: -$6,436.90 (-56%) |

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
| Volatility model | 55724 | 4.5% | 0.4% (226) | -640% | ❌ Worse |
| Momentum model | 55724 | 4.4% | 0.4% (226) | -664% | ❌ Worse |
| Mean-reversion model | 55724 | 7.9% | 0.4% (226) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55724 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12685 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6737 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3898 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10456 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6364 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4135 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23022 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16072 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10604 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55983 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22365 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16755 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95103 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 358 | 0% | -$6,436.90 | -56% | — |
| Sell at 2¢ | 4127 | 4% | -$9,927.88 | -87% | 47 sec |
| Sell at 3¢ | 2772 | 3% | -$9,905.82 | -87% | 49 sec |
| Sell at 5¢ | 1835 | 2% | -$9,766.15 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,397.55 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,669.24 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,817.90 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5568 | 23 | 11% | 4% | -61% | -81% | -82% |
| 2–5 min | 31263 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22981 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35276 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6250 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6248 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6241 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6229 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6228 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6224 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6196 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6186 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6181 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3263 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3195 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3133 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2859 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2805 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2781 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2715 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2710 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2700 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2612 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2328 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2189 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1878 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 812 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 784 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 773 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 696 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 548 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48073 | 196 | 4% | 2% | -53% | -87% | -86% |
| DOWN (bought NO) | 47030 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7491 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8467 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13595 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18300 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8068 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23889 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,626 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 5:14:54 AM | NATGAS | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:14:54 AM | SILVER | DOWN | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:14:35 AM | BNB | UP | 24 sec | -0.059% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:14:35 AM | ETH | DOWN | 24 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:14:35 AM | SOL | UP | 24 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:14:19 AM | HYPE | DOWN | 40 sec | +0.045% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:14:03 AM | DOGE | UP | 56 sec | -0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:14:03 AM | EURUSD | UP | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:14:03 AM | USDCAD | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:14:03 AM | USDJPY | UP | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:13:49 AM | 10YRRATE | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:13:49 AM | 5YRRATE | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:13:49 AM | BTC | DOWN | 70 sec | +0.110% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:13:49 AM | GBPUSD | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:13:49 AM | PLATINUM | DOWN | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:13:49 AM | USDMXN | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:12:16 AM | 30YRRATE | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:12:16 AM | ZEC | DOWN | 2.7 min | +0.413% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:11:09 AM | NEAR | DOWN | 3.8 min | +0.363% | 4¢ | ❌ Lost | -$0.15 |
| 12/29 5:10:03 AM | XRP | UP | 4.9 min | -0.331% | 12¢ | ❌ Lost | -$0.15 |
| 12/29 5:09:15 AM | WTI | UP | 5.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:07:53 AM | BRENT | UP | 7.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 4:59:22 AM | NEAR | UP | 38 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/29 4:58:33 AM | ZEC | UP | 86 sec | -0.213% | 0¢ | ❌ Lost | $0.00 |
| 12/29 4:58:17 AM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 4:58:17 AM | PLATINUM | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 4:57:44 AM | HYPE | UP | 2.2 min | -0.289% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 4:57:12 AM | 2YRRATE | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 4:57:12 AM | 30YRRATE | DOWN | 2.8 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/29 4:57:12 AM | USDJPY | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
