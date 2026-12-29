# 15-Minute 1¢ Study

*Updated Tue Dec 29, 7:21 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6745 finished bets | 1% | $152.70 | +21% | +2.26¢ | $113.65 / $39.05 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6371 | $70.00 | +10% |
| Momentum model ≥ 2%, hold to the close | 10468 | -$103.40 | -9% |
| Volatility model ≥ 2%, hold to the close | 12699 | -$104.50 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95350 | 95261 | 358 (0%) | 1.07% | -$6,454.30 (-56%) | Hold to the close: -$6,454.30 (-56%) |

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
| Volatility model | 55792 | 4.5% | 0.4% (226) | -641% | ❌ Worse |
| Momentum model | 55792 | 4.4% | 0.4% (226) | -665% | ❌ Worse |
| Mean-reversion model | 55792 | 7.9% | 0.4% (226) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55792 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12699 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6745 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3903 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10468 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6371 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4141 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23042 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16084 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10612 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56051 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22404 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16806 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95261 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 358 | 0% | -$6,454.30 | -56% | — |
| Sell at 2¢ | 4128 | 4% | -$9,945.02 | -87% | 47 sec |
| Sell at 3¢ | 2773 | 3% | -$9,922.83 | -87% | 49 sec |
| Sell at 5¢ | 1836 | 2% | -$9,782.90 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,414.95 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,686.64 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,835.30 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5575 | 23 | 11% | 4% | -61% | -81% | -82% |
| 2–5 min | 31314 | 157 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 23033 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35324 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6258 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6254 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6249 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6237 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6236 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6232 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6203 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6194 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6188 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3266 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3199 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3139 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2864 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2811 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2786 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2722 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2714 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2705 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2617 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2334 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2194 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1883 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 818 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 791 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 779 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 699 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 550 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48161 | 196 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 47100 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7503 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8478 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13630 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18309 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8069 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22159 | 100 | 5% | 2% | -48% | -87% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,613 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 7:14:59 AM | ETH | UP | 0 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:59 AM | GOLD | DOWN | 0 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:59 AM | NATGAS | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:43 AM | BTC | DOWN | 17 sec | +0.006% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:26 AM | DOGE | UP | 33 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:26 AM | SOL | UP | 33 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:10 AM | 10YRRATE | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:10 AM | COPPER | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:10 AM | GBPUSD | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:10 AM | XRP | UP | 49 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:13:54 AM | PALLADIUM | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:38 AM | BNB | UP | 82 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:13:38 AM | SILVER | DOWN | 82 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:13:38 AM | USDJPY | UP | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:21 AM | 5YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:21 AM | PLATINUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:21 AM | WTI | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:13:05 AM | NEAR | DOWN | 1.9 min | +0.311% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:12:49 AM | AUDUSD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:12:14 AM | BRENT | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:12:14 AM | ZEC | DOWN | 2.8 min | +0.432% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:11:58 AM | USDCAD | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:11:26 AM | EURUSD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:59:58 AM | EURUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:32 AM | GOLD | UP | 88 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | 5YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | DOGE | DOWN | 1.7 min | +0.232% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | SOL | DOWN | 1.7 min | +0.171% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | ZEC | DOWN | 1.7 min | +0.355% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
