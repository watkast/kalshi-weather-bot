# 15-Minute 1¢ Study

*Updated Wed Dec 30, 11:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6815 finished bets | 1% | $145.65 | +20% | +2.14¢ | $109.60 / $36.05 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6431 | $64.15 | +9% |
| Momentum model ≥ 2%, hold to the close | 10570 | -$114.65 | -10% |
| Volatility model ≥ 2%, hold to the close | 12831 | -$119.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96985 | 96896 | 366 (0%) | 1.07% | -$6,539.25 (-56%) | Hold to the close: -$6,539.25 (-56%) |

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
| Volatility model | 56532 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56532 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56532 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56532 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12831 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6815 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3949 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10570 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6431 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4179 | 35 | +22% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23344 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16306 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10763 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56791 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22884 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17221 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96896 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 366 | 0% | -$6,539.25 | -56% | — |
| Sell at 2¢ | 4202 | 4% | -$10,122.73 | -87% | 47 sec |
| Sell at 3¢ | 2820 | 3% | -$10,101.45 | -87% | 49 sec |
| Sell at 5¢ | 1869 | 2% | -$9,930.40 | -85% | 63 sec |
| Sell at 10¢ | 1103 | 1% | -$9,532.32 | -82% | 66 sec |
| Sell at 25¢ | 598 | 1% | -$8,787.87 | -75% | 81 sec |
| Sell at 50¢ | 379 | 0% | -$7,915.00 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5736 | 24 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 31866 | 161 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23357 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35921 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6341 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6335 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6331 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6321 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6318 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6314 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6282 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6278 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6271 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3329 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3263 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3201 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2931 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2866 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2839 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2782 | 12 | 3% | 1% | -60% | -78% | -78% |
| USDJPY | 2762 | 9 | 2% | 1% | -70% | -92% | -92% |
| COPPER | 2760 | 7 | 2% | 1% | -76% | -83% | -83% |
| PALLADIUM | 2673 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2397 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2257 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1945 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 834 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 801 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 797 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 716 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 594 | 2 | 2% | 1% | -69% | -81% | -81% |
| INX | 358 | 1 | 3% | 1% | -74% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49024 | 201 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47872 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7579 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8573 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13799 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18601 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8177 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22614 | 103 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,597 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 10:59:04 AM | SILVER | UP | 55 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:58:43 AM | EURUSD | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:58:43 AM | USDCAD | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:58:27 AM | BRENT | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:58:27 AM | PALLADIUM | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:58:27 AM | PLATINUM | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:57:56 AM | HYPE | UP | 2.0 min | -0.328% | 1¢ | ❌ Lost | $0.00 |
| 12/30 10:57:56 AM | NEAR | UP | 2.0 min | -0.894% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:57:56 AM | WTI | DOWN | 2.0 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:57:56 AM | ZEC | UP | 2.0 min | -0.838% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:56:48 AM | XRP | UP | 3.2 min | -0.269% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:56:30 AM | BTC | UP | 3.5 min | -0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:56:14 AM | ETH | UP | 3.8 min | -0.402% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:56:14 AM | SOL | UP | 3.8 min | -0.406% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:55:58 AM | DOGE | UP | 4.0 min | -0.463% | 1¢ | ❌ Lost | $0.00 |
| 12/30 10:55:06 AM | USDJPY | UP | 4.9 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/30 10:54:35 AM | BNB | UP | 5.4 min | -0.433% | 3¢ | ❌ Lost | -$0.15 |
| 12/30 10:52:54 AM | INX | UP | 7.1 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/30 10:44:44 AM | COPPER | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:44:44 AM | NATGAS | DOWN | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:44:12 AM | 30YRRATE | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:57 AM | AUDUSD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:57 AM | EURUSD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:57 AM | GOLD | UP | 62 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:57 AM | HYPE | UP | 62 sec | -0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:43:57 AM | PLATINUM | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:57 AM | SILVER | UP | 62 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:57 AM | ZEC | UP | 62 sec | -0.284% | 0¢ | ❌ Lost | $0.00 |
| 12/30 10:43:09 AM | BRENT | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 10:43:09 AM | NEAR | UP | 1.9 min | -0.568% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
