# 15-Minute 1¢ Study

*Updated Fri Dec 25, 3:18 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6404 finished bets | 1% | $176.50 | +26% | +2.76¢ | $90.25 / $86.25 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6085 | $99.70 | +16% |
| Volatility model ≥ 2%, hold to the close | 12089 | -$45.90 | -3% |
| Momentum model ≥ 2%, hold to the close | 9995 | -$91.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91537 | 91448 | 344 (0%) | 1.07% | -$6,206.00 (-56%) | Hold to the close: -$6,206.00 (-56%) |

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
| Volatility model | 53227 | 4.5% | 0.4% (219) | -635% | ❌ Worse |
| Momentum model | 53227 | 4.4% | 0.4% (219) | -660% | ❌ Worse |
| Mean-reversion model | 53227 | 7.9% | 0.4% (219) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53227 | 219 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12089 | 99 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6404 | 62 | +26% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3709 | 39 | +57% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9995 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6085 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3955 | 35 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21971 | 144 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15318 | 118 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10107 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53485 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21719 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91448 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 344 | 0% | -$6,206.00 | -56% | — |
| Sell at 2¢ | 3912 | 4% | -$9,570.88 | -87% | 47 sec |
| Sell at 3¢ | 2611 | 3% | -$9,569.71 | -87% | 49 sec |
| Sell at 5¢ | 1735 | 2% | -$9,432.25 | -86% | 63 sec |
| Sell at 10¢ | 1032 | 1% | -$9,082.08 | -82% | 66 sec |
| Sell at 25¢ | 561 | 1% | -$8,381.09 | -76% | 80 sec |
| Sell at 50¢ | 357 | 0% | -$7,562.25 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5250 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29933 | 152 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22197 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34053 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5973 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5970 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5963 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5956 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5949 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5948 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5913 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5911 | 32 | 5% | 2% | -24% | -86% | -87% |
| NEAR | 5902 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3170 | 11 | 4% | 2% | -56% | -79% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2639 | 11 | 3% | 1% | -61% | -81% | -80% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1793 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46194 | 187 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45254 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7140 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8021 | 33 | 3% | 1% | -31% | -89% | -89% |
| 0.1–0.2% | 12900 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17461 | 83 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7902 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22164 | 109 | 5% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,422 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 3:13:23 PM | HYPE | DOWN | 1.6 min | +0.446% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:13:23 PM | NEAR | DOWN | 1.6 min | +0.588% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:11:39 PM | ZEC | DOWN | 3.3 min | +1.142% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:10:12 PM | BNB | DOWN | 4.8 min | +0.420% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:10:12 PM | BTC | DOWN | 4.8 min | +0.715% | 2¢ | ❌ Lost | -$0.15 |
| 12/25 3:09:42 PM | XRP | DOWN | 5.3 min | +0.514% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:08:54 PM | DOGE | DOWN | 6.1 min | +0.829% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:08:52 PM | ETH | DOWN | 6.1 min | +0.895% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:08:52 PM | SOL | DOWN | 6.1 min | +0.757% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:59:53 PM | BTC | DOWN | 7 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:58:57 PM | BRENT | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:58:25 PM | WTI | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:57:20 PM | BTC | UP | 2.7 min | -0.227% | 100¢ | ✅ Won | $13.85 |
| 12/25 2:57:20 PM | HYPE | UP | 2.7 min | -0.397% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:57:20 PM | ZEC | UP | 2.7 min | -0.533% | 23¢ | ❌ Lost | -$0.15 |
| 12/25 2:56:28 PM | NEAR | UP | 3.5 min | -0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:56:28 PM | SOL | UP | 3.5 min | -0.299% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:55:33 PM | DOGE | UP | 4.5 min | -0.387% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:55:17 PM | ETH | UP | 4.7 min | -0.326% | 3¢ | ❌ Lost | -$0.15 |
| 12/25 2:54:46 PM | BNB | UP | 5.2 min | -0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:54:46 PM | XRP | UP | 5.2 min | -0.379% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:43:22 PM | WTI | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:42:30 PM | BRENT | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:41:21 PM | ETH | DOWN | 3.6 min | +0.422% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:41:05 PM | BTC | DOWN | 3.9 min | +0.466% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:41:05 PM | SOL | DOWN | 3.9 min | +0.402% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:40:13 PM | HYPE | DOWN | 4.8 min | +0.481% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:39:40 PM | BNB | DOWN | 5.3 min | +0.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:39:40 PM | DOGE | DOWN | 5.3 min | +0.543% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:39:40 PM | NEAR | DOWN | 5.3 min | +0.699% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
