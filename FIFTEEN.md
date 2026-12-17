# 15-Minute 1¢ Study

*Updated Thu Dec 17, 9:07 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5765 finished bets | 1% | $175.95 | +28% | +3.05¢ | $94.80 / $81.15 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5500 | $77.20 | +13% |
| Volatility model ≥ 2%, hold to the close | 10858 | -$81.80 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5765 | -$83.30 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81978 | 81898 | 296 (0%) | 1.07% | -$5,747.00 (-58%) | Hold to the close: -$5,747.00 (-58%) |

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
| Volatility model | 47897 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47897 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47897 | 7.9% | 0.4% (189) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47897 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10858 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5765 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3326 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9043 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5500 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3579 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19691 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13715 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9045 | 73 | -8% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48109 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19506 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14283 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81898 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 296 | 0% | -$5,747.00 | -58% | — |
| Sell at 2¢ | 3448 | 4% | -$8,658.52 | -88% | 47 sec |
| Sell at 3¢ | 2308 | 3% | -$8,654.88 | -88% | 49 sec |
| Sell at 5¢ | 1549 | 2% | -$8,520.15 | -86% | 63 sec |
| Sell at 10¢ | 931 | 1% | -$8,223.39 | -83% | 65 sec |
| Sell at 25¢ | 502 | 1% | -$7,599.38 | -77% | 80 sec |
| Sell at 50¢ | 315 | 0% | -$6,910.75 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4545 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26744 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20119 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30477 | 75 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5378 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5373 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5362 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5358 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5351 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5346 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5319 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5311 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5311 | 26 | 5% | 2% | -32% | -86% | -88% |
| GOLD | 2836 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2833 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2786 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2529 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2470 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2446 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2391 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2365 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2359 | 11 | 3% | 1% | -56% | -80% | -79% |
| PALLADIUM | 2295 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1981 | 9 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 1860 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1477 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 678 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 673 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 651 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 613 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 304 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 242 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41493 | 160 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40405 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6587 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7321 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11594 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15498 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7094 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18902 | 85 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,258 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 8:59:58 AM | INX | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:59:42 AM | BNB | UP | 18 sec | -0.125% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:42 AM | BTC | DOWN | 18 sec | +0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:42 AM | AUDUSD | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:59:42 AM | GOLD | DOWN | 18 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:59:42 AM | EURUSD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:59:25 AM | ETH | DOWN | 35 sec | +0.150% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:09 AM | SOL | UP | 51 sec | -0.181% | 1¢ | ❌ Lost | $0.00 |
| 12/17 8:59:09 AM | SILVER | UP | 51 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:09 AM | HYPE | UP | 51 sec | -0.228% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:58:53 AM | DOGE | UP | 67 sec | -0.208% | 43¢ | ❌ Lost | -$0.15 |
| 12/17 8:58:37 AM | COPPER | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:58:21 AM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:58:05 AM | USDCAD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:57:49 AM | USDMXN | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:57:33 AM | NATGAS | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:57:33 AM | USDJPY | DOWN | 2.5 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/17 8:57:17 AM | NEAR | UP | 2.7 min | -0.652% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:56:19 AM | XRP | UP | 3.7 min | -0.441% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:55:12 AM | ZEC | UP | 4.8 min | -1.077% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:52:59 AM | GBPUSD | DOWN | 7.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:44:47 AM | SOL | DOWN | 13 sec | +0.126% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:44:47 AM | NEAR | DOWN | 13 sec | +0.160% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:44:47 AM | NATGAS | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:44:47 AM | ZEC | UP | 13 sec | -0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:44:47 AM | SILVER | DOWN | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:44:47 AM | USDCAD | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:44:47 AM | USDMXN | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:44:47 AM | 10YRRATE | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:44:26 AM | PALLADIUM | UP | 34 sec | — | 5¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
