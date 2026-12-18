# 15-Minute 1¢ Study

*Updated Thu Dec 17, 5:20 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5789 finished bets | 1% | $187.25 | +30% | +3.23¢ | $93.75 / $93.50 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5521 | $102.50 | +18% |
| Volatility model ≥ 2%, hold to the close | 10906 | -$45.35 | -4% |
| Momentum model ≥ 2%, hold to the close | 9083 | -$72.65 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82571 | 82491 | 302 (0%) | 1.07% | -$5,738.30 (-58%) | Hold to the close: -$5,738.30 (-58%) |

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
| Volatility model | 48168 | 4.5% | 0.4% (193) | -647% | ❌ Worse |
| Momentum model | 48168 | 4.4% | 0.4% (193) | -670% | ❌ Worse |
| Mean-reversion model | 48168 | 7.9% | 0.4% (193) | -792% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48168 | 193 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10906 | 89 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5789 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3342 | 36 | +62% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9083 | 68 | -7% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5521 | 49 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3594 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19804 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13795 | 104 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9096 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48380 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19644 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14467 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82491 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 302 | 0% | -$5,738.30 | -58% | — |
| Sell at 2¢ | 3482 | 4% | -$8,710.98 | -87% | 47 sec |
| Sell at 3¢ | 2331 | 3% | -$8,707.21 | -87% | 49 sec |
| Sell at 5¢ | 1565 | 2% | -$8,571.05 | -86% | 63 sec |
| Sell at 10¢ | 938 | 1% | -$8,261.52 | -83% | 65 sec |
| Sell at 25¢ | 506 | 1% | -$7,633.44 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,931.05 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4613 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26925 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20224 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30716 | 78 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5409 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5403 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5393 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5387 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5381 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5376 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5349 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5341 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5341 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2858 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2851 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2808 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2543 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2491 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2468 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2405 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2386 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2375 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2310 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2002 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1881 | 4 | 3% | 1% | -80% | -90% | -90% |
| BRENT | 1494 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 322 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41771 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40720 | 139 | 4% | 2% | -61% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6614 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7359 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11645 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15586 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7161 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20116 | 95 | 4% | 2% | -44% | -85% | -85% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,253 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 5:14:59 PM | PALLADIUM | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:14:59 PM | AUDUSD | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:14:40 PM | USDCAD | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:14:40 PM | GOLD | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:14:40 PM | SILVER | UP | 19 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:14:24 PM | USDJPY | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:12:10 PM | EURUSD | UP | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:12:10 PM | NEAR | DOWN | 2.8 min | +0.677% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:11:37 PM | ZEC | DOWN | 3.4 min | +0.641% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:11:19 PM | BRENT | DOWN | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:11:03 PM | NATGAS | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:10:47 PM | WTI | DOWN | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:10:47 PM | GBPUSD | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:10:31 PM | COPPER | DOWN | 4.5 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/17 5:09:25 PM | HYPE | DOWN | 5.6 min | +0.703% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:08:32 PM | BNB | DOWN | 6.5 min | +0.609% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:08:01 PM | BTC | DOWN | 7.0 min | +0.756% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:07:42 PM | SOL | DOWN | 7.3 min | +0.789% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:07:26 PM | DOGE | DOWN | 7.5 min | +0.866% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:07:26 PM | ETH | DOWN | 7.5 min | +0.834% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:06:17 PM | XRP | DOWN | 8.7 min | +0.762% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 4:59:55 PM | SOL | DOWN | 5 sec | +0.144% | 0¢ | ❌ Lost | $0.00 |
| 12/17 4:59:55 PM | USDJPY | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 4:59:55 PM | USDCAD | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 4:59:55 PM | HYPE | DOWN | 5 sec | +0.006% | 0¢ | ❌ Lost | $0.00 |
| 12/17 4:59:55 PM | BTC | DOWN | 5 sec | +0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/17 4:59:55 PM | ZEC | DOWN | 5 sec | +0.087% | 0¢ | ❌ Lost | $0.00 |
| 12/17 4:59:55 PM | XRP | DOWN | 5 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/17 4:59:20 PM | NEAR | UP | 40 sec | -0.184% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 4:59:20 PM | ETH | DOWN | 40 sec | +0.036% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
