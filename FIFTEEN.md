# 15-Minute 1¢ Study

*Updated Sun Dec 27, 10:23 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6668 finished bets | 1% | $145.90 | +20% | +2.19¢ | $103.25 / $42.65 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6297 | $77.05 | +12% |
| Volatility model ≥ 2%, hold to the close | 12532 | -$99.30 | -7% |
| Momentum model ≥ 2%, hold to the close | 10334 | -$130.25 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93618 | 93529 | 348 (0%) | 1.07% | -$6,382.50 (-57%) | Hold to the close: -$6,382.50 (-57%) |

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
| Volatility model | 55025 | 4.5% | 0.4% (222) | -644% | ❌ Worse |
| Momentum model | 55025 | 4.4% | 0.4% (222) | -668% | ❌ Worse |
| Mean-reversion model | 55025 | 7.9% | 0.4% (222) | -789% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55025 | 222 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12532 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6668 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3855 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10334 | 74 | -11% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6297 | 53 | +12% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4094 | 35 | +25% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22742 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15872 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10490 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55283 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21891 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16355 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93529 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,382.50 | -57% | — |
| Sell at 2¢ | 4026 | 4% | -$9,759.74 | -87% | 47 sec |
| Sell at 3¢ | 2699 | 3% | -$9,753.89 | -87% | 49 sec |
| Sell at 5¢ | 1785 | 2% | -$9,618.25 | -85% | 63 sec |
| Sell at 10¢ | 1056 | 1% | -$9,269.14 | -82% | 66 sec |
| Sell at 25¢ | 573 | 1% | -$8,545.87 | -76% | 80 sec |
| Sell at 50¢ | 364 | 0% | -$7,719.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5428 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30680 | 153 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 22687 | 83 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34719 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6173 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6169 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6161 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6151 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6149 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6149 | 24 | 5% | 2% | -49% | -87% | -87% |
| XRP | 6116 | 22 | 4% | 2% | -54% | -88% | -88% |
| BTC | 6110 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6105 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3205 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3139 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3068 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2794 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2754 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2722 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2656 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2649 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2643 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2553 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2267 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2130 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1827 | 4 | 2% | 1% | -80% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 504 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47255 | 191 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46274 | 157 | 4% | 2% | -61% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7405 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8347 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13425 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 18024 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8021 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23265 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25658 | 73 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,666 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 10:14:57 PM | BRENT | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:14:57 PM | DOGE | UP | 3 sec | -0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:14:57 PM | WTI | UP | 3 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:14:39 PM | BTC | UP | 20 sec | -0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:14:23 PM | NATGAS | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:14:23 PM | SOL | UP | 36 sec | -0.081% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:14:23 PM | ZEC | UP | 36 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:14:07 PM | AUDUSD | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | COPPER | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | ETH | UP | 69 sec | -0.146% | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:13:51 PM | GOLD | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | HYPE | UP | 69 sec | -0.163% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | PALLADIUM | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | PLATINUM | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | SILVER | UP | 69 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:13:51 PM | USDMXN | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:13:51 PM | XRP | UP | 69 sec | -0.154% | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:12:51 PM | BNB | UP | 2.1 min | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/27 10:12:21 PM | EURUSD | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:11:26 PM | GBPUSD | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:11:11 PM | USDJPY | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 10:09:26 PM | NEAR | DOWN | 5.5 min | +0.787% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 9:59:54 PM | PALLADIUM | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 9:59:54 PM | WTI | DOWN | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 9:59:38 PM | ETH | DOWN | 21 sec | +0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/27 9:59:38 PM | GOLD | DOWN | 21 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 9:59:38 PM | USDCAD | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 9:59:38 PM | USDJPY | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 9:59:38 PM | XRP | DOWN | 21 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/27 9:59:16 PM | AUDUSD | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
