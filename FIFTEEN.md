# 15-Minute 1¢ Study

*Updated Wed Dec 30, 6:19 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6832 finished bets | 1% | $143.70 | +19% | +2.10¢ | $108.55 / $35.15 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6452 | $61.90 | +9% |
| Momentum model ≥ 2%, hold to the close | 10603 | -$118.40 | -10% |
| Volatility model ≥ 2%, hold to the close | 12877 | -$125.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97302 | 97211 | 367 (0%) | 1.07% | -$6,564.10 (-56%) | Hold to the close: -$6,564.10 (-56%) |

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
| Volatility model | 56700 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56700 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56700 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56700 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12877 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6832 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3956 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10603 | 77 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6452 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4192 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23433 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16371 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10797 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56959 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22968 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17284 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97211 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,564.10 | -56% | — |
| Sell at 2¢ | 4217 | 4% | -$10,157.68 | -87% | 47 sec |
| Sell at 3¢ | 2828 | 3% | -$10,137.18 | -87% | 49 sec |
| Sell at 5¢ | 1873 | 2% | -$9,966.65 | -85% | 63 sec |
| Sell at 10¢ | 1107 | 1% | -$9,565.93 | -82% | 66 sec |
| Sell at 25¢ | 600 | 1% | -$8,820.10 | -75% | 81 sec |
| Sell at 50¢ | 381 | 0% | -$7,940.35 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5767 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 31991 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23432 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36005 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6360 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6354 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6349 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6339 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6337 | 25 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 6333 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6301 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6297 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6289 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3339 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3275 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3213 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2943 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2874 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2848 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2791 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2770 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2770 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2682 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2406 | 12 | 3% | 1% | -53% | -91% | -91% |
| USDCAD | 2262 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1955 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 600 | 2 | 2% | 1% | -69% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49164 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 48047 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7590 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8584 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13822 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18687 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8214 | 34 | 7% | 3% | -56% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26570 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,607 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 6:13:53 PM | SILVER | UP | 66 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:13:53 PM | SOL | DOWN | 66 sec | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:13:53 PM | ZEC | UP | 66 sec | -0.794% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:13:37 PM | GOLD | UP | 82 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:12:15 PM | AUDUSD | DOWN | 2.8 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/30 6:12:00 PM | DOGE | DOWN | 3.0 min | +0.537% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 6:11:43 PM | PLATINUM | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:11:27 PM | NEAR | DOWN | 3.5 min | +0.942% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:10:38 PM | HYPE | DOWN | 4.3 min | +0.862% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:10:22 PM | BNB | DOWN | 4.6 min | +0.618% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:10:22 PM | XRP | DOWN | 4.6 min | +0.704% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:09:18 PM | BRENT | DOWN | 5.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:08:43 PM | BTC | DOWN | 6.3 min | +0.980% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:08:43 PM | ETH | DOWN | 6.3 min | +0.827% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:08:43 PM | WTI | DOWN | 6.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:07:53 PM | COPPER | UP | 7.1 min | — | 81¢ | ❌ Lost | -$0.15 |
| 12/30 5:59:51 PM | COPPER | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 5:59:51 PM | EURUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 5:59:17 PM | SILVER | UP | 43 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 5:58:46 PM | BTC | DOWN | 73 sec | +0.220% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 5:58:46 PM | DOGE | DOWN | 73 sec | +0.426% | 0¢ | ❌ Lost | $0.00 |
| 12/30 5:58:46 PM | USDJPY | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 5:58:46 PM | XRP | DOWN | 73 sec | +0.183% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 5:57:40 PM | USDMXN | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 5:57:24 PM | BRENT | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 5:57:24 PM | NATGAS | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 5:57:24 PM | SOL | DOWN | 2.6 min | +0.438% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 5:57:24 PM | WTI | DOWN | 2.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 5:57:09 PM | GBPUSD | UP | 2.8 min | — | 23¢ | ❌ Lost | -$0.15 |
| 12/30 5:56:48 PM | ETH | DOWN | 3.2 min | +0.561% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
