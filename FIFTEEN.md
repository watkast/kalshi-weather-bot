# 15-Minute 1¢ Study

*Updated Tue Dec 29, 12:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6754 finished bets | 1% | $151.50 | +21% | +2.24¢ | $112.90 / $38.60 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6378 | $69.25 | +10% |
| Momentum model ≥ 2%, hold to the close | 10478 | -$104.30 | -9% |
| Volatility model ≥ 2%, hold to the close | 12717 | -$106.75 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95511 | 95422 | 360 (0%) | 1.07% | -$6,444.15 (-56%) | Hold to the close: -$6,444.15 (-56%) |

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
| Volatility model | 55860 | 4.5% | 0.4% (226) | -641% | ❌ Worse |
| Momentum model | 55860 | 4.4% | 0.4% (226) | -666% | ❌ Worse |
| Mean-reversion model | 55860 | 7.9% | 0.4% (226) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55860 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12717 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6754 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3909 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10478 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6378 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4145 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23071 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16104 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10627 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56119 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22453 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16850 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95422 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 360 | 0% | -$6,444.15 | -56% | — |
| Sell at 2¢ | 4135 | 4% | -$9,961.05 | -87% | 47 sec |
| Sell at 3¢ | 2776 | 3% | -$9,939.51 | -87% | 49 sec |
| Sell at 5¢ | 1839 | 2% | -$9,798.80 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,404.80 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,676.49 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,825.15 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5584 | 23 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 31359 | 157 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 23071 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35393 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6266 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6261 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6257 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6244 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6244 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6239 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6210 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6202 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6196 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3272 | 12 | 4% | 2% | -54% | -79% | -79% |
| GOLD | 3206 | 11 | 6% | 2% | -57% | -83% | -84% |
| SILVER | 3146 | 14 | 6% | 3% | -46% | -83% | -80% |
| PLATINUM | 2871 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2815 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2791 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2728 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2717 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2710 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2623 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2342 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2201 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1890 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 819 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 781 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 702 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 553 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 343 | 1 | 3% | 1% | -73% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48263 | 198 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47159 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7507 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8490 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13648 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18334 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8078 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 22999 | 110 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,603 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 12:14:53 PM | HYPE | DOWN | 6 sec | -0.061% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:14:53 PM | NATGAS | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:14:53 PM | NEAR | UP | 6 sec | -0.180% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:37 PM | BNB | UP | 22 sec | -0.101% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:37 PM | BTC | UP | 22 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:37 PM | XRP | UP | 22 sec | -0.080% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:21 PM | ZEC | UP | 38 sec | -0.267% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:07 PM | ETH | UP | 53 sec | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:07 PM | SILVER | UP | 53 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:14:07 PM | SOL | UP | 53 sec | -0.226% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:13:40 PM | GOLD | UP | 79 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:13:40 PM | PALLADIUM | UP | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:13:40 PM | PLATINUM | UP | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:13:40 PM | USDCAD | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:13:08 PM | AUDUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:12:51 PM | USDJPY | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:36 PM | BRENT | UP | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:36 PM | WTI | UP | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:10:23 PM | DOGE | UP | 4.6 min | -0.408% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:59:51 AM | GOLD | UP | 9 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:59:35 AM | SILVER | UP | 25 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:59:19 AM | AUDUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:59:19 AM | EURUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:59:19 AM | HYPE | DOWN | 41 sec | +0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:59:02 AM | PALLADIUM | UP | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:58:34 AM | USDJPY | DOWN | 85 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:58:18 AM | NATGAS | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:58:02 AM | WTI | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:57:46 AM | BRENT | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:57:25 AM | PLATINUM | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
