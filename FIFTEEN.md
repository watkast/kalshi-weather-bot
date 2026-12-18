# 15-Minute 1¢ Study

*Updated Fri Dec 18, 2:24 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5866 finished bets | 1% | $221.30 | +35% | +3.77¢ | $89.25 / $132.05 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5592 | $137.75 | +23% |
| Volatility model ≥ 2%, hold to the close | 11058 | $6.65 | +1% |
| Momentum model ≥ 2%, hold to the close | 9210 | -$16.45 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84059 | 83979 | 315 (0%) | 1.07% | -$5,733.45 (-57%) | Hold to the close: -$5,733.45 (-57%) |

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
| Volatility model | 48838 | 4.5% | 0.4% (201) | -635% | ❌ Worse |
| Momentum model | 48838 | 4.4% | 0.4% (201) | -657% | ❌ Worse |
| Mean-reversion model | 48838 | 7.9% | 0.4% (201) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48838 | 201 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11058 | 94 | +1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5866 | 61 | +35% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3386 | 38 | +69% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9210 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5592 | 52 | +23% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3645 | 34 | +36% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20084 | 132 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13986 | 108 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9223 | 79 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49050 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20066 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14863 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83979 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 315 | 0% | -$5,733.45 | -57% | — |
| Sell at 2¢ | 3550 | 4% | -$8,870.45 | -87% | 47 sec |
| Sell at 3¢ | 2381 | 3% | -$8,864.86 | -87% | 49 sec |
| Sell at 5¢ | 1598 | 2% | -$8,726.75 | -86% | 63 sec |
| Sell at 10¢ | 959 | 1% | -$8,411.16 | -83% | 65 sec |
| Sell at 25¢ | 521 | 1% | -$7,760.94 | -77% | 80 sec |
| Sell at 50¢ | 330 | 0% | -$7,005.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4726 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27436 | 141 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20517 | 72 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 31287 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5483 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5477 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5465 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5461 | 17 | 5% | 2% | -60% | -86% | -86% |
| ETH | 5459 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5450 | 26 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5424 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5419 | 28 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5412 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2913 | 10 | 6% | 2% | -58% | -82% | -83% |
| WTI | 2911 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2856 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2594 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2547 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2521 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2453 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2443 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2432 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2360 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2052 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1934 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1547 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 706 | 2 | 3% | 1% | -74% | -81% | -80% |
| 30YRRATE | 706 | 1 | 2% | 1% | -87% | -96% | -94% |
| 5YRRATE | 681 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 635 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 363 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42539 | 171 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 41440 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6682 | 26 | 2% | 1% | -26% | -80% | -80% |
| 0.05–0.1% | 7433 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11794 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15868 | 73 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7258 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20366 | 99 | 4% | 2% | -42% | -86% | -85% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,220 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 2:14:48 PM | USDMXN | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:14:16 PM | 5YRRATE | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:14:16 PM | 10YRRATE | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:14:00 PM | HYPE | UP | 60 sec | -0.234% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:14:00 PM | PLATINUM | DOWN | 60 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:13:25 PM | ETH | UP | 1.6 min | -0.178% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:13:25 PM | USDJPY | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:13:10 PM | BTC | UP | 1.8 min | -0.218% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:12:54 PM | SOL | UP | 2.1 min | -0.297% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:32 PM | BRENT | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:16 PM | PALLADIUM | DOWN | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:16 PM | USDCAD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:16 PM | AUDUSD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:01 PM | WTI | DOWN | 4.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:10:45 PM | DOGE | UP | 4.2 min | -0.335% | 12¢ | ❌ Lost | -$0.15 |
| 12/18 2:10:29 PM | ZEC | UP | 4.5 min | -0.635% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:10:13 PM | NEAR | UP | 4.8 min | -0.718% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:10:13 PM | XRP | UP | 4.8 min | -0.325% | 4¢ | ❌ Lost | -$0.15 |
| 12/18 2:10:13 PM | BNB | UP | 4.8 min | -0.309% | 4¢ | ❌ Lost | -$0.15 |
| 12/18 2:09:23 PM | COPPER | DOWN | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:09:23 PM | EURUSD | DOWN | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:08:20 PM | GBPUSD | DOWN | 6.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:08:20 PM | SILVER | DOWN | 6.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:06:44 PM | GOLD | DOWN | 8.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:50 PM | ZEC | DOWN | 9 sec | +0.179% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:50 PM | NEAR | DOWN | 9 sec | +0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:50 PM | BRENT | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:50 PM | WTI | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:50 PM | XRP | DOWN | 9 sec | +0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:34 PM | ETH | DOWN | 25 sec | +0.149% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
