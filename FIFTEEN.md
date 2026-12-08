# 15-Minute 1¢ Study

*Updated Tue Dec 8, 11:35 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5452 finished bets | 1% | $208.20 | +35% | +3.82¢ | $82.55 / $125.65 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5202 | $92.75 | +17% |
| Volatility model ≥ 2%, hold to the close | 10262 | -$15.50 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5452 | -$51.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76385 | 76334 | 274 (0%) | 1.07% | -$5,387.80 (-58%) | Hold to the close: -$5,387.80 (-58%) |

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
| Volatility model | 45080 | 4.5% | 0.4% (178) | -656% | ❌ Worse |
| Momentum model | 45080 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 45080 | 7.9% | 0.4% (178) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45080 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10262 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5452 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3145 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8550 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5202 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3375 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18489 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12852 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8489 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45292 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18102 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12940 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76334 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,387.80 | -58% | — |
| Sell at 2¢ | 3171 | 4% | -$8,077.34 | -88% | 47 sec |
| Sell at 3¢ | 2121 | 3% | -$8,074.61 | -88% | 49 sec |
| Sell at 5¢ | 1422 | 2% | -$7,949.50 | -86% | 63 sec |
| Sell at 10¢ | 858 | 1% | -$7,665.82 | -83% | 65 sec |
| Sell at 25¢ | 464 | 1% | -$7,085.96 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,434.55 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4127 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24845 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18874 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28475 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5067 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5054 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5047 | 20 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5043 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5038 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5032 | 20 | 7% | 3% | -50% | -82% | -82% |
| BTC | 5006 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5004 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 5001 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2654 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2644 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2589 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2355 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2310 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2255 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2224 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2207 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2192 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2133 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1796 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1684 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1311 | 2 | 2% | 1% | -86% | -97% | -97% |
| 10YRRATE | 615 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 587 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 565 | 2 | 4% | 2% | -67% | -94% | -95% |
| 2YRRATE | 561 | 4 | 4% | 2% | -33% | -61% | -60% |
| INX | 193 | 1 | 3% | 1% | -52% | -95% | -96% |
| USDMXN | 167 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38799 | 142 | 4% | 2% | -58% | -88% | -88% |
| DOWN (bought NO) | 37535 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6308 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6961 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10916 | 37 | 4% | 2% | -55% | -89% | -89% |
| 0.2–0.5% | 14363 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6729 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17889 | 82 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18405 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,251 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 11:29:53 AM | USDJPY | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:29:53 AM | 5YRRATE | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:29:53 AM | GBPUSD | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:29:53 AM | NATGAS | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:29:35 AM | INX | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:29:19 AM | ZEC | UP | 40 sec | -0.195% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:28:47 AM | DOGE | UP | 73 sec | -0.259% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:28:47 AM | 30YRRATE | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:28:47 AM | USDMXN | DOWN | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:28:26 AM | SILVER | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:28:26 AM | COPPER | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:28:26 AM | AUDUSD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:27:39 AM | EURUSD | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:26:32 AM | USDCAD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:26:32 AM | XRP | UP | 3.5 min | -0.499% | 4¢ | ❌ Lost | -$0.15 |
| 12/8 11:26:32 AM | BTC | UP | 3.5 min | -0.487% | 11¢ | ❌ Lost | -$0.15 |
| 12/8 11:26:32 AM | BNB | UP | 3.5 min | -0.420% | 6¢ | ❌ Lost | -$0.15 |
| 12/8 11:26:13 AM | NEAR | UP | 3.8 min | -1.190% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:25:57 AM | ETH | UP | 4.0 min | -0.434% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:25:41 AM | HYPE | UP | 4.3 min | -0.717% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:14:57 AM | SILVER | DOWN | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:14:57 AM | USDJPY | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:14:57 AM | USDCAD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:14:57 AM | ZEC | DOWN | 2 sec | +2.837% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:14:57 AM | DOGE | DOWN | 2 sec | +1.133% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:14:57 AM | PLATINUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:14:57 AM | XRP | DOWN | 2 sec | +0.855% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:14:57 AM | SOL | DOWN | 2 sec | +1.224% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:14:57 AM | GBPUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:14:57 AM | GOLD | DOWN | 2 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
