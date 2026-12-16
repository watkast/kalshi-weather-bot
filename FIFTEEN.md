# 15-Minute 1¢ Study

*Updated Wed Dec 16, 12:34 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5724 finished bets | 1% | $180.75 | +29% | +3.16¢ | $68.60 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5456 | $82.15 | +14% |
| Volatility model ≥ 2%, hold to the close | 10769 | -$71.30 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5724 | -$78.50 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80917 | 80837 | 289 (0%) | 1.07% | -$5,713.45 (-59%) | Hold to the close: -$5,713.45 (-59%) |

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
| Volatility model | 47429 | 4.5% | 0.4% (183) | -668% | ❌ Worse |
| Momentum model | 47429 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47429 | 7.9% | 0.4% (183) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47429 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10769 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5724 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3307 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8965 | 65 | -10% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5456 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3552 | 31 | +28% | -67% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19506 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13585 | 100 | -18% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8964 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47641 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19203 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13993 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80837 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,713.45 | -59% | — |
| Sell at 2¢ | 3396 | 4% | -$8,540.49 | -88% | 47 sec |
| Sell at 3¢ | 2272 | 3% | -$8,537.37 | -87% | 49 sec |
| Sell at 5¢ | 1530 | 2% | -$8,400.95 | -86% | 63 sec |
| Sell at 10¢ | 918 | 1% | -$8,108.87 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,500.93 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,833.20 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4456 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26406 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19884 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30078 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5325 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5320 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5309 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5304 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5300 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5297 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5266 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5261 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5259 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2797 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2792 | 9 | 6% | 2% | -60% | -82% | -84% |
| SILVER | 2742 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2493 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2437 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2403 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2352 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2334 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2320 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2262 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1938 | 9 | 2% | 1% | -57% | -91% | -90% |
| USDCAD | 1823 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1445 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 663 | 2 | 3% | 1% | -72% | -80% | -80% |
| 30YRRATE | 657 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 635 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 601 | 4 | 3% | 1% | -38% | -63% | -62% |
| USDMXN | 268 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 234 | 1 | 3% | 1% | -60% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41016 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39821 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6554 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7274 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11477 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15294 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7027 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19481 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,279 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 12:29:56 PM | BNB | UP | 3 sec | -0.047% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:29:56 PM | 10YRRATE | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:29:40 PM | ETH | DOWN | 20 sec | +0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:29:40 PM | PALLADIUM | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:29:21 PM | USDMXN | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:29:21 PM | SOL | UP | 39 sec | -0.143% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:28:49 PM | NEAR | DOWN | 71 sec | +0.032% | 22¢ | ❌ Lost | -$0.15 |
| 12/16 12:28:49 PM | DOGE | UP | 71 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:28:49 PM | XRP | UP | 71 sec | -0.192% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:28:33 PM | USDJPY | DOWN | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:28:13 PM | WTI | UP | 1.8 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:28:13 PM | NATGAS | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:28:13 PM | HYPE | DOWN | 1.8 min | +0.376% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:27:57 PM | 30YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:27:41 PM | BRENT | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:27:26 PM | AUDUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:27:26 PM | COPPER | UP | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:26:52 PM | USDCAD | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:25:45 PM | ZEC | DOWN | 4.2 min | +0.939% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:25:14 PM | SILVER | UP | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:25:14 PM | GOLD | UP | 4.8 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/16 12:24:43 PM | GBPUSD | UP | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:56 PM | 2YRRATE | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:41 PM | USDCAD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:41 PM | 5YRRATE | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:41 PM | WTI | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:18 PM | 10YRRATE | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:18 PM | SOL | UP | 42 sec | -0.183% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:14:18 PM | HYPE | UP | 42 sec | -0.361% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:14:18 PM | DOGE | DOWN | 42 sec | +0.120% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
