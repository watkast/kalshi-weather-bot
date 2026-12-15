# 15-Minute 1¢ Study

*Updated Tue Dec 15, 12:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5678 finished bets | 1% | $184.80 | +30% | +3.25¢ | $70.70 / $114.10 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5409 | $86.50 | +15% |
| Volatility model ≥ 2%, hold to the close | 10681 | -$61.55 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5678 | -$74.45 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79888 | 79818 | 286 (0%) | 1.07% | -$5,631.70 (-58%) | Hold to the close: -$5,631.70 (-58%) |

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
| Volatility model | 47002 | 4.5% | 0.4% (182) | -665% | ❌ Worse |
| Momentum model | 47002 | 4.4% | 0.4% (182) | -688% | ❌ Worse |
| Mean-reversion model | 47002 | 7.9% | 0.4% (182) | -812% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47002 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10681 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5678 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3279 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8884 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5409 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3522 | 31 | +28% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19314 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13447 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8869 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47214 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18906 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13698 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79818 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,631.70 | -58% | — |
| Sell at 2¢ | 3347 | 4% | -$8,429.48 | -87% | 47 sec |
| Sell at 3¢ | 2234 | 3% | -$8,428.44 | -87% | 49 sec |
| Sell at 5¢ | 1503 | 2% | -$8,294.75 | -86% | 63 sec |
| Sell at 10¢ | 903 | 1% | -$8,004.77 | -83% | 65 sec |
| Sell at 25¢ | 484 | 1% | -$7,403.66 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,743.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4361 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26070 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19677 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29697 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5278 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5272 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5261 | 21 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 5255 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5252 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5250 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5217 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5216 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5213 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2762 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2751 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2702 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2455 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2404 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2366 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2314 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2299 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2287 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2225 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1899 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1786 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1410 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 644 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 637 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 617 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 585 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 239 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40526 | 152 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39292 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6516 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7231 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11393 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15119 | 62 | 7% | 3% | -53% | -86% | -86% |
| Over 0.5% | 6940 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20092 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22002 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,308 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 12:44:35 AM | GBPUSD | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:44:35 AM | PLATINUM | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:44:18 AM | HYPE | DOWN | 41 sec | +0.259% | 0¢ | ❌ Lost | $0.00 |
| 12/15 12:44:02 AM | WTI | DOWN | 57 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/15 12:43:46 AM | BNB | DOWN | 73 sec | +0.121% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:43:30 AM | NATGAS | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:43:13 AM | NEAR | UP | 1.8 min | -0.374% | 0¢ | ❌ Lost | $0.00 |
| 12/15 12:42:57 AM | GOLD | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:42:41 AM | DOGE | DOWN | 2.3 min | +0.221% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:42:41 AM | SILVER | DOWN | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:42:41 AM | COPPER | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:42:25 AM | ZEC | UP | 2.6 min | -0.469% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:42:25 AM | ETH | DOWN | 2.6 min | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:42:06 AM | XRP | DOWN | 2.9 min | +0.326% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:41:50 AM | BTC | DOWN | 3.1 min | +0.410% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:39:19 AM | USDCAD | UP | 5.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:29:58 AM | PLATINUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:29:58 AM | EURUSD | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:29:58 AM | BRENT | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:29:42 AM | SILVER | DOWN | 17 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:29:42 AM | USDCAD | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:28:56 AM | USDMXN | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:28:24 AM | XRP | UP | 1.6 min | -0.312% | 0¢ | ❌ Lost | $0.00 |
| 12/15 12:28:24 AM | ETH | UP | 1.6 min | -0.176% | 3¢ | ❌ Lost | -$0.15 |
| 12/15 12:28:08 AM | BNB | UP | 1.9 min | -0.315% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:27:51 AM | BTC | UP | 2.1 min | -0.326% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:26:46 AM | USDJPY | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 12:26:14 AM | SOL | UP | 3.8 min | -0.454% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:26:14 AM | DOGE | UP | 3.8 min | -0.457% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 12:26:14 AM | AUDUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
