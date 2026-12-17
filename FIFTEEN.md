# 15-Minute 1¢ Study

*Updated Thu Dec 17, 11:02 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5775 finished bets | 1% | $174.90 | +28% | +3.03¢ | $94.20 / $80.70 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5507 | $76.45 | +13% |
| Volatility model ≥ 2%, hold to the close | 10875 | -$83.60 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5775 | -$84.35 | -14% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82144 | 82064 | 297 (0%) | 1.07% | -$5,753.85 (-58%) | Hold to the close: -$5,753.85 (-58%) |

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
| Volatility model | 47963 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47963 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47963 | 7.9% | 0.4% (189) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47963 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10875 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5775 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3331 | 35 | +58% | -64% | -62% | -59% |
| Momentum model ≥ 2% | 9057 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5507 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3586 | 31 | +26% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19721 | 124 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13735 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9054 | 73 | -8% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48175 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19551 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14338 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82064 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 297 | 0% | -$5,753.85 | -58% | — |
| Sell at 2¢ | 3455 | 4% | -$8,677.55 | -88% | 47 sec |
| Sell at 3¢ | 2314 | 3% | -$8,673.39 | -88% | 49 sec |
| Sell at 5¢ | 1552 | 2% | -$8,539.05 | -86% | 63 sec |
| Sell at 10¢ | 931 | 1% | -$8,230.24 | -83% | 65 sec |
| Sell at 25¢ | 502 | 1% | -$7,606.23 | -77% | 80 sec |
| Sell at 50¢ | 315 | 0% | -$6,917.60 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4565 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26790 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20157 | 69 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30539 | 75 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5386 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5381 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5370 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5364 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5357 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5354 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5326 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5319 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5318 | 26 | 5% | 2% | -32% | -86% | -87% |
| GOLD | 2842 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2840 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2793 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2533 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2475 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2453 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2395 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2371 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2365 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2300 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1987 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1864 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1483 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 682 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 676 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 656 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 616 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 310 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 248 | 1 | 3% | 1% | -62% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41543 | 161 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40521 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6594 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7332 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11607 | 41 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 15518 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7109 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19068 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,254 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 10:59:57 AM | AUDUSD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:57 AM | DOGE | UP | 2 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:59:57 AM | ETH | DOWN | 2 sec | +0.007% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:59:41 AM | INX | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:41 AM | ZEC | DOWN | 19 sec | +0.144% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:41 AM | USDMXN | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:41 AM | USDCAD | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:22 AM | BNB | DOWN | 37 sec | -0.027% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:06 AM | NATGAS | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:06 AM | XRP | UP | 53 sec | -0.129% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:59:06 AM | GBPUSD | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:58:34 AM | PALLADIUM | DOWN | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:58:34 AM | EURUSD | DOWN | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:58:13 AM | BTC | DOWN | 1.8 min | +0.174% | 4¢ | ❌ Lost | -$0.15 |
| 12/17 10:58:13 AM | SOL | DOWN | 1.8 min | +0.214% | 3¢ | ❌ Lost | -$0.15 |
| 12/17 10:58:13 AM | USDJPY | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:58:13 AM | HYPE | UP | 1.8 min | -0.329% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:57:57 AM | COPPER | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:57:41 AM | SILVER | DOWN | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:57:26 AM | BRENT | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:57:26 AM | PLATINUM | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:57:26 AM | WTI | DOWN | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:56:35 AM | NEAR | UP | 3.4 min | -0.626% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:56:19 AM | GOLD | DOWN | 3.7 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:55 AM | 30YRRATE | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:55 AM | 2YRRATE | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:55 AM | SILVER | DOWN | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:44:55 AM | NATGAS | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:55 AM | GBPUSD | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:55 AM | BNB | UP | 5 sec | -0.076% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
