# 15-Minute 1¢ Study

*Updated Wed Dec 16, 12:31 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5713 finished bets | 1% | $181.65 | +29% | +3.18¢ | $69.35 / $112.30 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5444 | $83.20 | +14% |
| Volatility model ≥ 2%, hold to the close | 10746 | -$68.90 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5713 | -$77.60 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80504 | 80424 | 288 (0%) | 1.07% | -$5,676.30 (-58%) | Hold to the close: -$5,676.30 (-58%) |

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
| Volatility model | 47274 | 4.5% | 0.4% (182) | -668% | ❌ Worse |
| Momentum model | 47274 | 4.4% | 0.4% (182) | -692% | ❌ Worse |
| Mean-reversion model | 47274 | 7.9% | 0.4% (182) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47274 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10746 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5713 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3297 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8946 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5444 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3543 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19431 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13538 | 100 | -18% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8932 | 73 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47486 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19091 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13847 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80424 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 288 | 0% | -$5,676.30 | -58% | — |
| Sell at 2¢ | 3373 | 4% | -$8,495.32 | -88% | 47 sec |
| Sell at 3¢ | 2254 | 3% | -$8,493.24 | -87% | 49 sec |
| Sell at 5¢ | 1518 | 2% | -$8,357.60 | -86% | 63 sec |
| Sell at 10¢ | 910 | 1% | -$8,068.20 | -83% | 66 sec |
| Sell at 25¢ | 489 | 1% | -$7,459.71 | -77% | 80 sec |
| Sell at 50¢ | 306 | 0% | -$6,788.80 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4422 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26257 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19799 | 67 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29933 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5307 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5302 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5291 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5286 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5283 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5279 | 23 | 5% | 2% | -44% | -86% | -86% |
| XRP | 5248 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5246 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5244 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2784 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2775 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2728 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2478 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2427 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2388 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2338 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2316 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2307 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2249 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1923 | 9 | 2% | 1% | -56% | -91% | -90% |
| USDCAD | 1812 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1432 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 649 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 643 | 1 | 2% | 1% | -85% | -96% | -94% |
| 5YRRATE | 623 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 590 | 4 | 3% | 2% | -37% | -62% | -62% |
| USDMXN | 254 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40828 | 153 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39596 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6544 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7265 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11450 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15224 | 62 | 7% | 3% | -53% | -86% | -85% |
| Over 0.5% | 6988 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20346 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,299 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 12:29:51 AM | USDCAD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:29:51 AM | NEAR | DOWN | 9 sec | +0.123% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:29:32 AM | ZEC | UP | 27 sec | -0.262% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:29:16 AM | WTI | DOWN | 43 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:29:00 AM | BRENT | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:27:53 AM | NATGAS | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:26:30 AM | COPPER | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:46 AM | GOLD | DOWN | 5.2 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:15 AM | PLATINUM | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:15 AM | SILVER | DOWN | 5.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:15 AM | BTC | DOWN | 5.8 min | +0.667% | 2¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:15 AM | XRP | DOWN | 5.8 min | +0.585% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:15 AM | PALLADIUM | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:15 AM | DOGE | DOWN | 5.8 min | +0.638% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:23:56 AM | BNB | DOWN | 6.0 min | +0.478% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:23:56 AM | SOL | DOWN | 6.0 min | +0.638% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:23:24 AM | USDMXN | UP | 6.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:23:08 AM | ETH | DOWN | 6.9 min | +0.525% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:23:08 AM | HYPE | DOWN | 6.9 min | +0.718% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:51 AM | NATGAS | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:17 AM | USDCAD | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:17 AM | WTI | DOWN | 43 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:14:01 AM | AUDUSD | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:44 AM | HYPE | UP | 75 sec | -0.234% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:26 AM | EURUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:26 AM | NEAR | UP | 1.6 min | -0.367% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:13:26 AM | COPPER | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:10 AM | BRENT | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:54 AM | USDJPY | DOWN | 2.1 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:19 AM | SILVER | UP | 2.7 min | — | 3¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
