# 15-Minute 1¢ Study

*Updated Tue Dec 8, 3:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5462 finished bets | 1% | $207.15 | +35% | +3.79¢ | $81.95 / $125.20 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5213 | $105.55 | +19% |
| Volatility model ≥ 2%, hold to the close | 10288 | -$18.20 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5462 | -$52.10 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76649 | 76598 | 277 (0%) | 1.07% | -$5,377.30 (-58%) | Hold to the close: -$5,377.30 (-58%) |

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
| Volatility model | 45205 | 4.5% | 0.4% (181) | -650% | ❌ Worse |
| Momentum model | 45205 | 4.4% | 0.4% (181) | -673% | ❌ Worse |
| Mean-reversion model | 45205 | 7.9% | 0.4% (181) | -794% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45205 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10288 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5462 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3153 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8564 | 65 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5213 | 47 | +19% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3381 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18551 | 122 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12896 | 100 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8518 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45417 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18169 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13012 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76598 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,377.30 | -58% | — |
| Sell at 2¢ | 3188 | 4% | -$8,104.42 | -88% | 47 sec |
| Sell at 3¢ | 2135 | 3% | -$8,100.65 | -88% | 49 sec |
| Sell at 5¢ | 1432 | 2% | -$7,974.50 | -86% | 63 sec |
| Sell at 10¢ | 864 | 1% | -$7,689.46 | -83% | 65 sec |
| Sell at 25¢ | 468 | 1% | -$7,104.22 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,445.80 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4135 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24935 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18938 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28577 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5081 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5068 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5062 | 21 | 5% | 2% | -46% | -87% | -86% |
| DOGE | 5057 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5052 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5046 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5019 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5017 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5015 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2665 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2655 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2599 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2362 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2317 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2264 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2232 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2213 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2201 | 11 | 2% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2136 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1804 | 7 | 2% | 1% | -64% | -91% | -91% |
| USDCAD | 1692 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1319 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 596 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 573 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 173 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38931 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37667 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6316 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6975 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10941 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14426 | 62 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6744 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18636 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,249 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 2:59:42 PM | BRENT | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:59:26 PM | 5YRRATE | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:59:26 PM | SILVER | DOWN | 34 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 2:59:26 PM | USDMXN | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:59:10 PM | 30YRRATE | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:59:10 PM | NATGAS | UP | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:58:55 PM | BNB | DOWN | 64 sec | +0.011% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:58:55 PM | 2YRRATE | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:58:37 PM | WTI | UP | 83 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 2:57:49 PM | XRP | UP | 2.2 min | -0.189% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:57:28 PM | ZEC | UP | 2.5 min | -0.487% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:57:12 PM | SOL | UP | 2.8 min | -0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:55 PM | COPPER | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:55 PM | DOGE | UP | 3.1 min | -0.237% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:55 PM | HYPE | UP | 3.1 min | -0.413% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:41 PM | PLATINUM | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:23 PM | ETH | UP | 3.6 min | -0.210% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:23 PM | BTC | UP | 3.6 min | -0.246% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:56:23 PM | GOLD | DOWN | 3.6 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/8 2:55:34 PM | NEAR | UP | 4.4 min | -0.911% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:44:21 PM | SOL | DOWN | 39 sec | +0.135% | 0¢ | ❌ Lost | $0.00 |
| 12/8 2:44:21 PM | NATGAS | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:44:05 PM | ETH | DOWN | 55 sec | +0.208% | 0¢ | ❌ Lost | $0.00 |
| 12/8 2:44:05 PM | BTC | DOWN | 55 sec | +0.204% | 0¢ | ❌ Lost | $0.00 |
| 12/8 2:43:49 PM | BNB | DOWN | 71 sec | +0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/8 2:43:49 PM | ZEC | DOWN | 71 sec | +0.317% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 2:43:33 PM | XRP | DOWN | 87 sec | +0.215% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 2:42:57 PM | ETH | UP | 2.0 min | -0.130% | 100¢ | ✅ Won | $13.85 |
| 12/8 2:42:57 PM | DOGE | UP | 2.0 min | -0.199% | 99¢ | ✅ Won | $13.85 |
| 12/8 2:42:26 PM | WTI | DOWN | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
