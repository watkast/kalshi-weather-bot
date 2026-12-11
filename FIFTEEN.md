# 15-Minute 1¢ Study

*Updated Thu Dec 10, 8:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5560 finished bets | 1% | $197.85 | +33% | +3.56¢ | $77.45 / $120.40 |

*Expect about **75 buys a day** (~$11.30/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5298 | $98.05 | +18% |
| Volatility model ≥ 2%, hold to the close | 10461 | -$36.20 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5560 | -$61.40 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78028 | 77958 | 283 (0%) | 1.07% | -$5,457.40 (-58%) | Hold to the close: -$5,457.40 (-58%) |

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
| Volatility model | 45821 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45821 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45821 | 7.9% | 0.4% (181) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45821 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10461 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5560 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3203 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8697 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5298 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3436 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18844 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13122 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8669 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46033 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18547 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13378 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77958 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,457.40 | -58% | — |
| Sell at 2¢ | 3260 | 4% | -$8,249.80 | -88% | 47 sec |
| Sell at 3¢ | 2182 | 3% | -$8,246.42 | -88% | 49 sec |
| Sell at 5¢ | 1467 | 2% | -$8,115.85 | -86% | 63 sec |
| Sell at 10¢ | 886 | 1% | -$7,824.74 | -83% | 65 sec |
| Sell at 25¢ | 477 | 1% | -$7,224.53 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,554.90 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4248 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25424 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19235 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29038 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5146 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5138 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5130 | 21 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 5127 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5120 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5117 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5086 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5086 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5083 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2714 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2703 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2653 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2410 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2361 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2315 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2273 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2262 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2245 | 11 | 2% | 1% | -54% | -79% | -79% |
| PALLADIUM | 2181 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1853 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1742 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1368 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 633 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 616 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 597 | 3 | 4% | 2% | -53% | -94% | -95% |
| 2YRRATE | 577 | 4 | 3% | 2% | -35% | -62% | -61% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 210 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39575 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38383 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6371 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7049 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11074 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14674 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6850 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21365 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,223 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/10 8:14:55 PM | ZEC | DOWN | 5 sec | +0.152% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:55 PM | PLATINUM | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:39 PM | BRENT | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:39 PM | COPPER | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:39 PM | WTI | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:39 PM | GBPUSD | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:17 PM | NEAR | UP | 42 sec | -0.391% | 0¢ | ❌ Lost | $0.00 |
| 12/10 8:14:17 PM | XRP | UP | 42 sec | -0.232% | 0¢ | ❌ Lost | $0.00 |
| 12/10 8:14:17 PM | USDMXN | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:01 PM | USDCAD | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:14:01 PM | USDJPY | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 8:13:45 PM | ETH | UP | 74 sec | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 8:13:31 PM | HYPE | UP | 89 sec | -0.217% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 8:13:12 PM | BNB | UP | 1.8 min | -0.311% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 8:12:56 PM | BTC | UP | 2.0 min | -0.369% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 8:12:56 PM | DOGE | UP | 2.0 min | -0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 8:12:56 PM | SOL | UP | 2.0 min | -0.359% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 8:11:16 PM | AUDUSD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:57 PM | COPPER | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:57 PM | AUDUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:57 PM | USDJPY | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:57 PM | GOLD | UP | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/10 7:59:41 PM | USDCAD | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:41 PM | GBPUSD | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:21 PM | PALLADIUM | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:21 PM | PLATINUM | DOWN | 39 sec | — | 3¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:21 PM | SOL | UP | 39 sec | -0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 7:59:05 PM | EURUSD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 7:58:34 PM | BNB | UP | 86 sec | -0.231% | 0¢ | ❌ Lost | $0.00 |
| 12/10 7:58:34 PM | DOGE | UP | 86 sec | -0.159% | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
