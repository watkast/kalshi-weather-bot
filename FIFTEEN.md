# 15-Minute 1¢ Study

*Updated Tue Dec 29, 6:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6775 finished bets | 1% | $149.55 | +20% | +2.21¢ | $111.70 / $37.85 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6396 | $67.75 | +10% |
| Momentum model ≥ 2%, hold to the close | 10504 | -$106.85 | -9% |
| Volatility model ≥ 2%, hold to the close | 12749 | -$110.20 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95902 | 95812 | 363 (0%) | 1.07% | -$6,448.35 (-56%) | Hold to the close: -$6,448.35 (-56%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 56058 | 4.5% | 0.4% (229) | -639% | ❌ Worse |
| Momentum model | 56058 | 4.4% | 0.4% (229) | -663% | ❌ Worse |
| Mean-reversion model | 56058 | 7.9% | 0.4% (229) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56058 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12749 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6775 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3925 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10504 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6396 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4158 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23149 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16162 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10664 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56317 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22554 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16941 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95812 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 363 | 0% | -$6,448.35 | -56% | — |
| Sell at 2¢ | 4158 | 4% | -$10,001.27 | -87% | 47 sec |
| Sell at 3¢ | 2792 | 3% | -$9,979.47 | -87% | 49 sec |
| Sell at 5¢ | 1851 | 2% | -$9,837.20 | -85% | 63 sec |
| Sell at 10¢ | 1095 | 1% | -$9,437.90 | -82% | 66 sec |
| Sell at 25¢ | 592 | 1% | -$8,702.83 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,837.10 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5615 | 24 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 31489 | 159 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23145 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35548 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6288 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6283 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6278 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6267 | 28 | 5% | 2% | -41% | -86% | -86% |
| SOL | 6266 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6263 | 20 | 5% | 2% | -58% | -86% | -86% |
| XRP | 6231 | 24 | 4% | 2% | -50% | -88% | -87% |
| BTC | 6223 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6218 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3286 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3219 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3160 | 14 | 6% | 3% | -46% | -83% | -80% |
| PLATINUM | 2884 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2828 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2804 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2742 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2726 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2724 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2635 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2355 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2216 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1902 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 823 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 705 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 561 | 2 | 2% | 1% | -67% | -80% | -80% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48418 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47394 | 164 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7539 | 27 | 1% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8513 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13705 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18394 | 87 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 8104 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,608 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 6:04:36 PM | PALLADIUM | UP | 10.4 min | — | — | In play | — |
| 12/29 5:59:45 PM | BTC | DOWN | 15 sec | +0.020% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:59:45 PM | SOL | UP | 15 sec | -0.012% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:59:45 PM | USDJPY | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:59:45 PM | XRP | DOWN | 15 sec | +0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:59:22 PM | BNB | DOWN | 38 sec | -0.011% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:59:06 PM | NATGAS | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:34 PM | ZEC | DOWN | 86 sec | +0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:11 PM | WTI | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:55 PM | NEAR | UP | 2.1 min | -0.783% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:23 PM | DOGE | UP | 2.6 min | -0.244% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:23 PM | ETH | UP | 2.6 min | -0.164% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:23 PM | GBPUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:23 PM | HYPE | DOWN | 2.6 min | +0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:00 PM | BRENT | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:00 PM | EURUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:00 PM | USDCAD | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:30 PM | COPPER | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:30 PM | GOLD | DOWN | 5.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:30 PM | PALLADIUM | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:30 PM | SILVER | DOWN | 5.5 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:14 PM | AUDUSD | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:14 PM | PLATINUM | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:44:12 PM | GBPUSD | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:44:12 PM | USDMXN | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:23 PM | AUDUSD | DOWN | 1.6 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:23 PM | BTC | DOWN | 1.6 min | +0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:43:23 PM | SILVER | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:23 PM | XRP | DOWN | 1.6 min | +0.133% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:01 PM | ETH | DOWN | 2.0 min | +0.159% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
