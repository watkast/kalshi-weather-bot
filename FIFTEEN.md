# 15-Minute 1¢ Study

*Updated Tue Dec 15, 9:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5705 finished bets | 1% | $182.40 | +30% | +3.20¢ | $69.65 / $112.75 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5435 | $83.95 | +15% |
| Volatility model ≥ 2%, hold to the close | 10732 | -$67.55 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5705 | -$76.85 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80300 | 80220 | 288 (0%) | 1.07% | -$5,651.85 (-58%) | Hold to the close: -$5,651.85 (-58%) |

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
| Volatility model | 47178 | 4.5% | 0.4% (182) | -668% | ❌ Worse |
| Momentum model | 47178 | 4.4% | 0.4% (182) | -691% | ❌ Worse |
| Mean-reversion model | 47178 | 7.9% | 0.4% (182) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47178 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10732 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5705 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3292 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8930 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5435 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3539 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19397 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13518 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8916 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47390 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19025 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13805 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80220 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 288 | 0% | -$5,651.85 | -58% | — |
| Sell at 2¢ | 3365 | 4% | -$8,472.95 | -87% | 47 sec |
| Sell at 3¢ | 2249 | 3% | -$8,470.74 | -87% | 49 sec |
| Sell at 5¢ | 1515 | 2% | -$8,335.10 | -86% | 63 sec |
| Sell at 10¢ | 909 | 1% | -$8,045.06 | -83% | 66 sec |
| Sell at 25¢ | 488 | 1% | -$7,438.57 | -77% | 80 sec |
| Sell at 50¢ | 306 | 0% | -$6,764.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4397 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26194 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19758 | 67 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29858 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5297 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5291 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5281 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5275 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5272 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5269 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5237 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5235 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5233 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2776 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2766 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2718 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2471 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2418 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2382 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2329 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2311 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2299 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2241 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1916 | 9 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1803 | 3 | 3% | 1% | -84% | -95% | -95% |
| BRENT | 1425 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 649 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 643 | 1 | 2% | 1% | -85% | -96% | -94% |
| 5YRRATE | 623 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 590 | 4 | 3% | 2% | -37% | -62% | -62% |
| USDMXN | 248 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40712 | 153 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39508 | 135 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6533 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7255 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11433 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15182 | 62 | 7% | 3% | -53% | -86% | -85% |
| Over 0.5% | 6972 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20306 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22190 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,297 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 9:44:53 PM | BRENT | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:44:53 PM | ZEC | UP | 6 sec | -0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:44:53 PM | USDCAD | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:44:53 PM | WTI | UP | 6 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:44:20 PM | DOGE | UP | 39 sec | -0.058% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:44:20 PM | COPPER | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:44:04 PM | GBPUSD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:44:04 PM | USDJPY | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:43:48 PM | ETH | UP | 71 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:43:31 PM | HYPE | UP | 88 sec | -0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 9:43:31 PM | USDMXN | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:43:31 PM | SOL | UP | 88 sec | -0.158% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:43:13 PM | BNB | UP | 1.8 min | -0.184% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 9:43:13 PM | BTC | UP | 1.8 min | -0.152% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:43:13 PM | XRP | UP | 1.8 min | -0.134% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 9:43:13 PM | EURUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:42:57 PM | NEAR | UP | 2.0 min | -0.369% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:41:34 PM | SILVER | UP | 3.4 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:41:34 PM | AUDUSD | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:41:18 PM | PLATINUM | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:41:18 PM | GOLD | UP | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 9:40:27 PM | PALLADIUM | UP | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:29:52 PM | BRENT | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:29:52 PM | WTI | UP | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:29:52 PM | COPPER | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 9:29:38 PM | ZEC | UP | 22 sec | -0.203% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:29:38 PM | BNB | DOWN | 22 sec | -0.016% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:29:38 PM | DOGE | DOWN | 22 sec | +0.011% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 9:29:38 PM | XRP | DOWN | 22 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/15 9:29:19 PM | NEAR | UP | 40 sec | -0.205% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
