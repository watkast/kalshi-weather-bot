# 15-Minute 1¢ Study

*Updated Wed Dec 16, 11:21 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5721 finished bets | 1% | $181.05 | +29% | +3.16¢ | $68.90 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5452 | $82.60 | +14% |
| Volatility model ≥ 2%, hold to the close | 10762 | -$70.40 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5721 | -$78.20 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80799 | 80719 | 289 (0%) | 1.07% | -$5,698.00 (-58%) | Hold to the close: -$5,698.00 (-58%) |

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
| Volatility model | 47385 | 4.5% | 0.4% (183) | -668% | ❌ Worse |
| Momentum model | 47385 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47385 | 7.9% | 0.4% (183) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47385 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10762 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5721 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3304 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8959 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5452 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3549 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19483 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13568 | 100 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 8951 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47597 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19171 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13951 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80719 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,698.00 | -58% | — |
| Sell at 2¢ | 3388 | 4% | -$8,527.12 | -88% | 47 sec |
| Sell at 3¢ | 2267 | 3% | -$8,523.87 | -87% | 49 sec |
| Sell at 5¢ | 1527 | 2% | -$8,387.45 | -86% | 63 sec |
| Sell at 10¢ | 916 | 1% | -$8,096.04 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,485.48 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,817.75 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4437 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26361 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19858 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30050 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5320 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5315 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5304 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5299 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5295 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5292 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5261 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5257 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5254 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2792 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2788 | 9 | 6% | 2% | -60% | -82% | -84% |
| SILVER | 2738 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2490 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2435 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2398 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2348 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2329 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2317 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2257 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1933 | 9 | 2% | 1% | -57% | -91% | -90% |
| USDCAD | 1820 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1441 | 2 | 2% | 1% | -87% | -97% | -96% |
| 10YRRATE | 658 | 2 | 3% | 1% | -72% | -80% | -79% |
| 30YRRATE | 653 | 1 | 3% | 1% | -86% | -95% | -94% |
| 5YRRATE | 632 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 598 | 4 | 3% | 2% | -38% | -63% | -62% |
| USDMXN | 264 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 231 | 1 | 3% | 1% | -60% | -94% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40976 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39743 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6551 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7272 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11471 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15275 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7013 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18568 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,283 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 11:14:48 AM | AUDUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:48 AM | SOL | UP | 12 sec | -0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:14:48 AM | ETH | DOWN | 12 sec | +0.010% | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:14:48 AM | USDJPY | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:48 AM | NATGAS | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:32 AM | PLATINUM | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:32 AM | SILVER | UP | 28 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:14:32 AM | INX | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:32 AM | BNB | UP | 28 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:14:16 AM | COPPER | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:01 AM | 30YRRATE | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:01 AM | USDCAD | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:14:01 AM | BTC | UP | 58 sec | -0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:13:41 AM | 10YRRATE | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:13:41 AM | 5YRRATE | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:13:41 AM | HYPE | UP | 78 sec | -0.380% | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:13:25 AM | GBPUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:13:09 AM | BRENT | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:13:09 AM | WTI | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:12:53 AM | XRP | DOWN | 2.1 min | +0.223% | 2¢ | ❌ Lost | -$0.15 |
| 12/16 11:12:53 AM | DOGE | DOWN | 2.1 min | +0.314% | 12¢ | ❌ Lost | -$0.15 |
| 12/16 11:11:46 AM | ZEC | DOWN | 3.2 min | +0.841% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:10:52 AM | NEAR | DOWN | 4.1 min | +0.641% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:10:21 AM | GOLD | UP | 4.6 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/16 11:10:03 AM | PALLADIUM | UP | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:49 AM | PALLADIUM | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:33 AM | DOGE | DOWN | 26 sec | +0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:59:17 AM | USDJPY | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:17 AM | NATGAS | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:58:27 AM | ETH | UP | 1.6 min | -0.226% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
