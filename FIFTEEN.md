# 15-Minute 1¢ Study

*Updated Thu Dec 17, 11:23 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5776 finished bets | 1% | $174.90 | +28% | +3.03¢ | $94.20 / $80.70 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5508 | $76.45 | +13% |
| Volatility model ≥ 2%, hold to the close | 10878 | -$83.75 | -7% |
| Volatility model ≥ 5%, sell at 50¢ | 5776 | -$84.35 | -14% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82168 | 82088 | 297 (0%) | 1.07% | -$5,756.55 (-58%) | Hold to the close: -$5,756.55 (-58%) |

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
| Volatility model | 47972 | 4.5% | 0.4% (189) | -656% | ❌ Worse |
| Momentum model | 47972 | 4.4% | 0.4% (189) | -680% | ❌ Worse |
| Mean-reversion model | 47972 | 7.9% | 0.4% (189) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47972 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10878 | 86 | -7% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5776 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3332 | 35 | +58% | -64% | -62% | -59% |
| Momentum model ≥ 2% | 9059 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5508 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3587 | 31 | +26% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19725 | 124 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13737 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9055 | 73 | -8% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48184 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19557 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14347 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82088 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 297 | 0% | -$5,756.55 | -58% | — |
| Sell at 2¢ | 3456 | 4% | -$8,679.99 | -88% | 47 sec |
| Sell at 3¢ | 2315 | 3% | -$8,675.70 | -88% | 49 sec |
| Sell at 5¢ | 1553 | 2% | -$8,541.10 | -86% | 63 sec |
| Sell at 10¢ | 931 | 1% | -$8,232.94 | -83% | 65 sec |
| Sell at 25¢ | 502 | 1% | -$7,608.93 | -77% | 80 sec |
| Sell at 50¢ | 315 | 0% | -$6,920.30 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4566 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26794 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20161 | 69 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30554 | 75 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5387 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5382 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5371 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5365 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5358 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5355 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5327 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5320 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5319 | 26 | 5% | 2% | -32% | -86% | -87% |
| GOLD | 2843 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2841 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2794 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2533 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2476 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2454 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2396 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2372 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2366 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2300 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1987 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1865 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1484 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 683 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 677 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 657 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 616 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 311 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 249 | 1 | 3% | 1% | -63% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41552 | 161 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40536 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6594 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7335 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11609 | 41 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 15522 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7109 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19092 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,252 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 11:14:57 AM | BRENT | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:57 AM | WTI | UP | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:57 AM | SOL | DOWN | 2 sec | +0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:57 AM | NEAR | DOWN | 2 sec | -0.098% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:57 AM | COPPER | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:38 AM | INX | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:38 AM | USDMXN | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:38 AM | 10YRRATE | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:22 AM | 30YRRATE | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:22 AM | NATGAS | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:22 AM | 5YRRATE | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:22 AM | XRP | UP | 38 sec | -0.077% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:06 AM | DOGE | UP | 54 sec | -0.174% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:06 AM | USDJPY | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:06 AM | ETH | UP | 54 sec | -0.204% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:13:49 AM | ZEC | DOWN | 70 sec | +0.237% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:13:49 AM | SILVER | DOWN | 70 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:13:16 AM | GOLD | DOWN | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:13:00 AM | USDCAD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:12:44 AM | BNB | DOWN | 2.2 min | +0.173% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:12:44 AM | HYPE | UP | 2.2 min | -0.355% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:12:28 AM | BTC | DOWN | 2.5 min | +0.363% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:12:28 AM | EURUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:08:16 AM | GBPUSD | UP | 6.7 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:57 AM | AUDUSD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:57 AM | DOGE | UP | 2 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:59:57 AM | ETH | DOWN | 2 sec | +0.007% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:59:41 AM | INX | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:41 AM | ZEC | DOWN | 19 sec | +0.144% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:41 AM | USDMXN | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
