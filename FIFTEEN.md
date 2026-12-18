# 15-Minute 1¢ Study

*Updated Fri Dec 18, 3:05 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5824 finished bets | 1% | $197.80 | +31% | +3.40¢ | $91.65 / $106.15 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5556 | $113.05 | +19% |
| Volatility model ≥ 2%, hold to the close | 10973 | -$39.30 | -3% |
| Momentum model ≥ 2%, hold to the close | 9145 | -$65.85 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83281 | 83201 | 306 (0%) | 1.07% | -$5,765.25 (-57%) | Hold to the close: -$5,765.25 (-57%) |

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
| Volatility model | 48503 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48503 | 4.4% | 0.4% (194) | -670% | ❌ Worse |
| Mean-reversion model | 48503 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48503 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10973 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5824 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3366 | 37 | +65% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9145 | 69 | -6% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5556 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3620 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19934 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13887 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9159 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48715 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19849 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14637 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83201 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 306 | 0% | -$5,765.25 | -57% | — |
| Sell at 2¢ | 3509 | 4% | -$8,786.91 | -87% | 47 sec |
| Sell at 3¢ | 2347 | 3% | -$8,783.92 | -87% | 49 sec |
| Sell at 5¢ | 1574 | 2% | -$8,648.15 | -86% | 63 sec |
| Sell at 10¢ | 944 | 1% | -$8,336.61 | -83% | 65 sec |
| Sell at 25¢ | 510 | 1% | -$7,703.15 | -77% | 80 sec |
| Sell at 50¢ | 321 | 0% | -$6,972.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4667 | 19 | 10% | 4% | -61% | -82% | -84% |
| 2–5 min | 27154 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20369 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 30998 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5446 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5441 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5429 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5423 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5420 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5412 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5386 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5379 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5379 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2886 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2880 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2829 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2568 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2520 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2494 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2431 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2415 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2403 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2335 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2028 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1908 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1517 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 691 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 689 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 667 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 625 | 4 | 3% | 1% | -40% | -65% | -64% |
| USDMXN | 343 | 0 | 1% | 1% | -100% | -99% | -98% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42163 | 164 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41038 | 142 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6653 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7405 | 33 | 3% | 1% | -26% | -89% | -88% |
| 0.1–0.2% | 11731 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15719 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7192 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20787 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,246 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 2:59:44 AM | GOLD | DOWN | 16 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:59:28 AM | 10YRRATE | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:59:11 AM | ZEC | UP | 48 sec | -0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:58:35 AM | EURUSD | DOWN | 85 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:58:19 AM | AUDUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:58:04 AM | XRP | UP | 1.9 min | -0.212% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:58:04 AM | SILVER | DOWN | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:58:04 AM | USDCAD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:58:04 AM | GBPUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:58:04 AM | DOGE | UP | 1.9 min | -0.201% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:57:46 AM | COPPER | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:57:46 AM | HYPE | UP | 2.2 min | -0.380% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:56:23 AM | BRENT | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:56:23 AM | 30YRRATE | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:56:23 AM | 2YRRATE | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:56:23 AM | 5YRRATE | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:56:07 AM | WTI | DOWN | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:56:07 AM | NEAR | UP | 3.9 min | -0.409% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:55:51 AM | BNB | UP | 4.2 min | -0.464% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:55:51 AM | BTC | UP | 4.2 min | -0.386% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:55:51 AM | ETH | UP | 4.2 min | -0.462% | 1¢ | ❌ Lost | $0.00 |
| 12/18 2:55:02 AM | SOL | UP | 5.0 min | -0.415% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:27 AM | XRP | DOWN | 33 sec | -0.013% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:27 AM | SILVER | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:27 AM | GOLD | UP | 33 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:27 AM | NEAR | DOWN | 33 sec | +0.182% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:44:11 AM | SOL | UP | 49 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:43:40 AM | ETH | UP | 79 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:43:40 AM | USDJPY | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:43:06 AM | AUDUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
