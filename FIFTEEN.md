# 15-Minute 1¢ Study

*Updated Mon Dec 14, 2:25 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5663 finished bets | 1% | $186.75 | +31% | +3.30¢ | $71.60 / $115.15 |

*Expect about **73 buys a day** (~$11.02/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5396 | $88.30 | +15% |
| Volatility model ≥ 2%, hold to the close | 10653 | -$57.80 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5663 | -$72.50 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79485 | 79414 | 284 (0%) | 1.07% | -$5,608.55 (-59%) | Hold to the close: -$5,608.55 (-59%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 46819 | 4.5% | 0.4% (181) | -666% | ❌ Worse |
| Momentum model | 46819 | 4.4% | 0.4% (181) | -689% | ❌ Worse |
| Mean-reversion model | 46819 | 7.9% | 0.4% (181) | -814% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46819 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10653 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5663 | 57 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3270 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8857 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5396 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3511 | 31 | +29% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19239 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13400 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8837 | 73 | -5% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47031 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18783 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13600 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79414 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,608.55 | -59% | — |
| Sell at 2¢ | 3322 | 4% | -$8,384.83 | -87% | 47 sec |
| Sell at 3¢ | 2220 | 3% | -$8,382.75 | -87% | 49 sec |
| Sell at 5¢ | 1494 | 2% | -$8,249.45 | -86% | 63 sec |
| Sell at 10¢ | 896 | 1% | -$7,962.79 | -83% | 66 sec |
| Sell at 25¢ | 479 | 1% | -$7,369.06 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,706.05 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4335 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25921 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19576 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29569 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5257 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5251 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5241 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5236 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5230 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5230 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5197 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5195 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5194 | 25 | 5% | 2% | -33% | -86% | -88% |
| WTI | 2746 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2736 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2687 | 11 | 5% | 2% | -51% | -83% | -84% |
| PLATINUM | 2440 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2393 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2350 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2298 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2285 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2271 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2211 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1883 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1773 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1394 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 640 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 632 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 611 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 583 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 228 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40311 | 150 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39103 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6506 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7213 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11355 | 39 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 15030 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6912 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19830 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21860 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,316 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 2:24:53 AM | HYPE | UP | 5.1 min | -0.575% | — | In play | — |
| 12/14 2:14:47 AM | SOL | UP | 12 sec | -0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/14 2:14:31 AM | HYPE | DOWN | 28 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/14 2:14:31 AM | NATGAS | UP | 28 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 2:14:31 AM | USDMXN | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:14:15 AM | SILVER | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:14:15 AM | BRENT | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:58 AM | BTC | UP | 61 sec | -0.142% | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:58 AM | ZEC | UP | 61 sec | -0.268% | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:58 AM | WTI | UP | 61 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:58 AM | BNB | UP | 61 sec | -0.123% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:42 AM | XRP | UP | 77 sec | -0.167% | 0¢ | ❌ Lost | $0.00 |
| 12/14 2:13:26 AM | GOLD | UP | 1.6 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:10 AM | AUDUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:13:10 AM | USDCAD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:12:21 AM | USDJPY | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:12:21 AM | GBPUSD | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 2:11:00 AM | NEAR | DOWN | 4.0 min | +0.409% | 2¢ | ❌ Lost | -$0.15 |
| 12/14 2:10:25 AM | DOGE | UP | 4.6 min | -0.408% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 2:10:25 AM | ETH | UP | 4.6 min | -0.322% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:49 AM | DOGE | UP | 10 sec | -0.065% | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:49 AM | BRENT | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:33 AM | COPPER | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:33 AM | USDCAD | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:33 AM | WTI | DOWN | 26 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:17 AM | GBPUSD | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:59:17 AM | ETH | UP | 43 sec | -0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:58:58 AM | USDMXN | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:58:58 AM | EURUSD | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:58:42 AM | NEAR | UP | 78 sec | -0.212% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
