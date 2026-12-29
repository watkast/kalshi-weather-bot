# 15-Minute 1¢ Study

*Updated Mon Dec 28, 9:53 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6723 finished bets | 1% | $140.50 | +19% | +2.09¢ | $114.85 / $25.65 |

*Expect about **73 buys a day** (~$10.97/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6352 | $71.65 | +11% |
| Momentum model ≥ 2%, hold to the close | 10428 | -$112.90 | -10% |
| Volatility model ≥ 2%, hold to the close | 12654 | -$113.70 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94767 | 94678 | 354 (0%) | 1.07% | -$6,440.40 (-57%) | Hold to the close: -$6,440.40 (-57%) |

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
| Volatility model | 55542 | 4.5% | 0.4% (225) | -641% | ❌ Worse |
| Momentum model | 55542 | 4.4% | 0.4% (225) | -665% | ❌ Worse |
| Mean-reversion model | 55542 | 7.9% | 0.4% (225) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55542 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12654 | 99 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6723 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3890 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10428 | 76 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6352 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4127 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22961 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16025 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10576 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55801 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22235 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16642 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94678 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,440.40 | -57% | — |
| Sell at 2¢ | 4088 | 4% | -$9,885.52 | -87% | 47 sec |
| Sell at 3¢ | 2745 | 3% | -$9,877.85 | -87% | 49 sec |
| Sell at 5¢ | 1817 | 2% | -$9,739.35 | -85% | 63 sec |
| Sell at 10¢ | 1074 | 1% | -$9,387.46 | -82% | 66 sec |
| Sell at 25¢ | 582 | 1% | -$8,657.98 | -76% | 80 sec |
| Sell at 50¢ | 370 | 0% | -$7,806.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5515 | 22 | 11% | 4% | -62% | -81% | -83% |
| 2–5 min | 31114 | 156 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 22895 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35139 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6229 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6228 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6220 | 27 | 7% | 3% | -45% | -82% | -82% |
| SOL | 6209 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6209 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6205 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6175 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6166 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6160 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3246 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3182 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3114 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2839 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2789 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2763 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2701 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2696 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2685 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2595 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2313 | 11 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2171 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1862 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 538 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47820 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46858 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7465 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8437 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13546 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18232 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8059 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26009 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,644 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 9:44:49 PM | DOGE | DOWN | 10 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:44:49 PM | GOLD | UP | 10 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:44:49 PM | XRP | UP | 10 sec | -0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:44:28 PM | ETH | DOWN | 32 sec | +0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:44:28 PM | WTI | UP | 32 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:44:12 PM | BRENT | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:44:12 PM | SOL | DOWN | 48 sec | +0.071% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:43:56 PM | EURUSD | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:43:56 PM | USDJPY | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:43:41 PM | HYPE | UP | 78 sec | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:43:41 PM | NEAR | UP | 78 sec | -0.310% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:42:56 PM | SILVER | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:42:56 PM | USDMXN | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:42:24 PM | USDCAD | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:42:07 PM | COPPER | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:42:07 PM | PALLADIUM | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:41:51 PM | PLATINUM | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:41:35 PM | ZEC | DOWN | 3.4 min | +0.426% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:40:22 PM | AUDUSD | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:40:22 PM | BNB | UP | 4.6 min | -0.172% | 20¢ | ❌ Lost | -$0.15 |
| 12/28 9:40:07 PM | GBPUSD | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:29:50 PM | HYPE | DOWN | 10 sec | -0.008% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:29:50 PM | NATGAS | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:29:50 PM | PLATINUM | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:29:50 PM | USDCAD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:29:35 PM | AUDUSD | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:29:35 PM | BTC | UP | 25 sec | -0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:29:35 PM | ETH | UP | 25 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:29:35 PM | SOL | UP | 25 sec | -0.060% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:29:35 PM | USDJPY | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
