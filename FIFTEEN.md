# 15-Minute 1¢ Study

*Updated Wed Dec 23, 1:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6276 finished bets | 1% | $176.15 | +26% | +2.81¢ | $82.10 / $94.05 |

*Expect about **73 buys a day** (~$10.88/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5964 | $98.00 | +16% |
| Volatility model ≥ 2%, hold to the close | 11808 | -$40.30 | -3% |
| Momentum model ≥ 2%, hold to the close | 9804 | -$83.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89462 | 89373 | 338 (0%) | 1.07% | -$6,052.10 (-56%) | Hold to the close: -$6,052.10 (-56%) |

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
| Volatility model | 51901 | 4.5% | 0.4% (216) | -632% | ❌ Worse |
| Momentum model | 51901 | 4.4% | 0.4% (216) | -657% | ❌ Worse |
| Mean-reversion model | 51901 | 7.9% | 0.4% (216) | -772% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51901 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11808 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6276 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3628 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9804 | 73 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5964 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3873 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21426 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14924 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9850 | 84 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52158 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21271 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15944 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89373 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 338 | 0% | -$6,052.10 | -56% | — |
| Sell at 2¢ | 3809 | 4% | -$9,401.76 | -87% | 47 sec |
| Sell at 3¢ | 2549 | 3% | -$9,397.99 | -87% | 49 sec |
| Sell at 5¢ | 1696 | 2% | -$9,261.70 | -86% | 63 sec |
| Sell at 10¢ | 1014 | 1% | -$8,909.76 | -83% | 66 sec |
| Sell at 25¢ | 551 | 1% | -$8,218.29 | -76% | 80 sec |
| Sell at 50¢ | 350 | 0% | -$7,413.60 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5097 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29260 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21745 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33257 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5831 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5820 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5812 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5807 | 24 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5804 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5802 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5765 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5762 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5755 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3078 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3072 | 11 | 4% | 1% | -55% | -78% | -79% |
| SILVER | 3009 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2741 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2690 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2655 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2597 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2587 | 7 | 2% | 1% | -75% | -96% | -95% |
| NATGAS | 2565 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2503 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2201 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2073 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1706 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 779 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 761 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 741 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 678 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 456 | 1 | 1% | 0% | -80% | -78% | -78% |
| INX | 323 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45197 | 184 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 44176 | 154 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6978 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7846 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12585 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16945 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7744 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21495 | 105 | 4% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,339 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 1:14:56 PM | EURUSD | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:14:56 PM | SOL | UP | 3 sec | -0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:14:40 PM | BTC | DOWN | 19 sec | +0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:14:40 PM | XRP | DOWN | 19 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:14:24 PM | COPPER | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:14:24 PM | PLATINUM | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:14:24 PM | PALLADIUM | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:14:24 PM | AUDUSD | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:14:08 PM | DOGE | UP | 52 sec | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:14:08 PM | GOLD | DOWN | 52 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:14:08 PM | USDJPY | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:14:08 PM | SILVER | DOWN | 52 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:14:08 PM | BNB | UP | 52 sec | -0.152% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:13:48 PM | 30YRRATE | UP | 72 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:13:32 PM | ETH | DOWN | 88 sec | +0.124% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:13:32 PM | INX | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:13:16 PM | HYPE | DOWN | 1.7 min | +0.281% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:12:25 PM | NEAR | DOWN | 2.6 min | +0.367% | 5¢ | ❌ Lost | $0.00 |
| 12/23 1:12:25 PM | ZEC | DOWN | 2.6 min | +0.703% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:12:09 PM | BRENT | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:10:24 PM | WTI | DOWN | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:49 PM | NATGAS | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:49 PM | INX | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:49 PM | ZEC | UP | 11 sec | -0.058% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:49 PM | BTC | UP | 11 sec | -0.046% | 0¢ | ❌ Lost | $0.00 |
| 12/23 12:59:33 PM | PLATINUM | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:33 PM | 30YRRATE | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:33 PM | NEAR | DOWN | 27 sec | +0.100% | 0¢ | ❌ Lost | $0.00 |
| 12/23 12:59:33 PM | USDJPY | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:59:17 PM | WTI | UP | 43 sec | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
