# 15-Minute 1¢ Study

*Updated Tue Dec 15, 2:24 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5685 finished bets | 1% | $184.20 | +30% | +3.24¢ | $70.40 / $113.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5414 | $86.05 | +15% |
| Volatility model ≥ 2%, hold to the close | 10696 | -$63.35 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5685 | -$75.05 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80011 | 79941 | 286 (0%) | 1.07% | -$5,646.70 (-59%) | Hold to the close: -$5,646.70 (-59%) |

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
| Volatility model | 47056 | 4.5% | 0.4% (182) | -667% | ❌ Worse |
| Momentum model | 47056 | 4.4% | 0.4% (182) | -690% | ❌ Worse |
| Mean-reversion model | 47056 | 7.9% | 0.4% (182) | -815% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47056 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10696 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5685 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3282 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8895 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5414 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3525 | 31 | +28% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19347 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13477 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8888 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47268 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18943 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13730 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79941 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,646.70 | -59% | — |
| Sell at 2¢ | 3351 | 4% | -$8,443.44 | -87% | 47 sec |
| Sell at 3¢ | 2238 | 3% | -$8,441.88 | -87% | 49 sec |
| Sell at 5¢ | 1506 | 2% | -$8,307.80 | -86% | 63 sec |
| Sell at 10¢ | 904 | 1% | -$8,018.46 | -83% | 66 sec |
| Sell at 25¢ | 485 | 1% | -$7,415.35 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,758.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4378 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26103 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19705 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29742 | 72 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5284 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5278 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5267 | 21 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 5261 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5258 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5256 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5223 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5222 | 25 | 5% | 2% | -34% | -86% | -87% |
| NEAR | 5219 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2767 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2755 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2707 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2460 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2409 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2370 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2318 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2301 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2291 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2230 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1903 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1790 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1415 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 646 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 640 | 1 | 2% | 1% | -85% | -96% | -94% |
| 5YRRATE | 620 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 587 | 4 | 3% | 2% | -36% | -62% | -62% |
| USDMXN | 242 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40588 | 152 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39353 | 134 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6521 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7235 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11401 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15138 | 62 | 7% | 3% | -53% | -86% | -86% |
| Over 0.5% | 6958 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20215 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22002 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,306 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 2:14:52 AM | SILVER | DOWN | 8 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:14:52 AM | USDMXN | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:14:52 AM | 5YRRATE | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:14:52 AM | EURUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:14:52 AM | GBPUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:14:20 AM | 10YRRATE | DOWN | 39 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:14:20 AM | COPPER | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:13:37 AM | BRENT | UP | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:13:37 AM | 30YRRATE | DOWN | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:13:21 AM | 2YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:13:21 AM | WTI | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:13:21 AM | ZEC | DOWN | 1.6 min | +0.340% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:13:04 AM | BTC | DOWN | 1.9 min | +0.237% | 0¢ | ❌ Lost | $0.00 |
| 12/15 2:12:48 AM | BNB | DOWN | 2.2 min | +0.283% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:12:16 AM | AUDUSD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:12:16 AM | GOLD | DOWN | 2.7 min | — | 10¢ | ❌ Lost | -$0.15 |
| 12/15 2:11:10 AM | ETH | DOWN | 3.8 min | +0.354% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:11:10 AM | NEAR | DOWN | 3.8 min | +0.668% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:10:53 AM | XRP | DOWN | 4.1 min | +0.380% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:10:21 AM | PLATINUM | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:09:46 AM | SOL | DOWN | 5.2 min | +0.611% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:09:46 AM | DOGE | DOWN | 5.2 min | +0.527% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:09:46 AM | HYPE | DOWN | 5.2 min | +0.767% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:47 AM | NEAR | DOWN | 12 sec | -0.097% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:47 AM | 5YRRATE | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:47 AM | WTI | DOWN | 12 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:31 AM | GOLD | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:59:31 AM | NATGAS | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:57 AM | PALLADIUM | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:41 AM | USDMXN | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
