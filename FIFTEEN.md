# 15-Minute 1¢ Study

*Updated Tue Dec 8, 1:09 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5456 finished bets | 1% | $207.75 | +35% | +3.81¢ | $82.40 / $125.35 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5207 | $92.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 10274 | -$17.00 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5456 | -$51.50 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76502 | 76451 | 274 (0%) | 1.07% | -$5,402.35 (-58%) | Hold to the close: -$5,402.35 (-58%) |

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
| Volatility model | 45133 | 4.5% | 0.4% (178) | -657% | ❌ Worse |
| Momentum model | 45133 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 45133 | 7.9% | 0.4% (178) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45133 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10274 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5456 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3148 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8555 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5207 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3377 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18515 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12869 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8502 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45345 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18134 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12972 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76451 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,402.35 | -58% | — |
| Sell at 2¢ | 3179 | 4% | -$8,089.81 | -88% | 47 sec |
| Sell at 3¢ | 2128 | 3% | -$8,086.43 | -88% | 49 sec |
| Sell at 5¢ | 1425 | 2% | -$7,962.10 | -86% | 63 sec |
| Sell at 10¢ | 860 | 1% | -$7,677.75 | -83% | 65 sec |
| Sell at 25¢ | 465 | 1% | -$7,097.20 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,449.10 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4133 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24878 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18908 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28519 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5073 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5060 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5053 | 20 | 4% | 2% | -48% | -87% | -86% |
| DOGE | 5049 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5044 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5037 | 20 | 7% | 3% | -50% | -82% | -82% |
| BTC | 5012 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5010 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5007 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2659 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2648 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2594 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2358 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2313 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2259 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2229 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2209 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2196 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2135 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1801 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1687 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1315 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 615 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 592 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 568 | 2 | 4% | 2% | -67% | -94% | -95% |
| 2YRRATE | 562 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 197 | 1 | 3% | 1% | -53% | -95% | -96% |
| USDMXN | 169 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38857 | 142 | 4% | 2% | -58% | -88% | -88% |
| DOWN (bought NO) | 37594 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6308 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6968 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10927 | 37 | 4% | 2% | -55% | -89% | -89% |
| 0.2–0.5% | 14391 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6736 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18489 | 77 | 4% | 2% | -51% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,249 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 12:59:40 PM | PLATINUM | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:40 PM | AUDUSD | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:40 PM | EURUSD | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:40 PM | USDJPY | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:40 PM | BTC | UP | 19 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:59:40 PM | COPPER | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:05 PM | PALLADIUM | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:05 PM | BRENT | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:59:05 PM | USDCAD | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:58:49 PM | WTI | UP | 70 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:58:33 PM | 30YRRATE | DOWN | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:58:33 PM | NATGAS | UP | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:58:33 PM | INX | DOWN | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:58:13 PM | ZEC | UP | 1.8 min | -0.345% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:58:13 PM | 5YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:57:57 PM | XRP | UP | 2.0 min | -0.251% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:57:57 PM | DOGE | UP | 2.0 min | -0.271% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:57:57 PM | HYPE | UP | 2.0 min | -0.318% | 1¢ | ❌ Lost | $0.00 |
| 12/8 12:57:26 PM | SOL | UP | 2.5 min | -0.323% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:56:19 PM | GOLD | UP | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:55:28 PM | SILVER | UP | 4.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:55:28 PM | NEAR | UP | 4.5 min | -0.960% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:55:28 PM | BNB | UP | 4.5 min | -0.330% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:55:12 PM | ETH | UP | 4.8 min | -0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:56 PM | PALLADIUM | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:56 PM | COPPER | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:56 PM | INX | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:41 PM | PLATINUM | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:22 PM | USDJPY | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:06 PM | NATGAS | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
