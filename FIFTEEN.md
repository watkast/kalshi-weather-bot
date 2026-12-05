# 15-Minute 1¢ Study

*Updated Fri Dec 4, 7:10 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5332 finished bets | 1% | $205.75 | +36% | +3.86¢ | $89.15 / $116.60 |

*Expect about **79 buys a day** (~$11.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5052 | $94.05 | +18% |
| Volatility model ≥ 2%, hold to the close | 9963 | $5.75 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5332 | -$53.00 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73738 | 73685 | 269 (0%) | 1.07% | -$5,149.85 (-58%) | Hold to the close: -$5,149.85 (-58%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 43362 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 43362 | 4.5% | 0.4% (173) | -686% | ❌ Worse |
| Mean-reversion model | 43362 | 7.9% | 0.4% (173) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43362 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9963 | 85 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5332 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3086 | 34 | +64% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8290 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5052 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3294 | 30 | +32% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17780 | 118 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12394 | 97 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8219 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43574 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17593 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73685 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,149.85 | -58% | — |
| Sell at 2¢ | 3041 | 4% | -$7,803.19 | -88% | 47 sec |
| Sell at 3¢ | 2045 | 3% | -$7,796.30 | -87% | 49 sec |
| Sell at 5¢ | 1380 | 2% | -$7,668.85 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,388.00 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,827.66 | -77% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,180.60 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3934 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23872 | 119 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18272 | 61 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 27594 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4879 | 22 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 4861 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4856 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4849 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4848 | 22 | 5% | 2% | -42% | -86% | -86% |
| ETH | 4842 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4816 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4812 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4811 | 17 | 4% | 2% | -55% | -88% | -88% |
| WTI | 2580 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2183 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2123 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1619 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1248 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 139 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37515 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36170 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6232 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6848 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10718 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13753 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6008 | 26 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18494 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17211 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17908 | 76 | 4% | 2% | -50% | -86% | -86% |
| Evening (6pm–12am) | 20072 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,119 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 7:10:38 PM | ETH | DOWN | 4.4 min | +1.257% | — | In play | — |
| 12/4 7:10:22 PM | XRP | DOWN | 4.6 min | +1.257% | — | In play | — |
| 12/4 6:59:54 PM | WTI | DOWN | 6 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:59:37 PM | DOGE | UP | 22 sec | -0.298% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:59:37 PM | BNB | UP | 22 sec | -0.223% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:59:19 PM | XRP | UP | 40 sec | -0.366% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:58:47 PM | SOL | UP | 72 sec | -0.726% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:58:31 PM | ETH | UP | 89 sec | -0.508% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:57:23 PM | BTC | UP | 2.6 min | -0.943% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 6:56:48 PM | NEAR | UP | 3.2 min | -1.893% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:55:42 PM | HYPE | UP | 4.3 min | -1.416% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 6:55:26 PM | ZEC | UP | 4.6 min | -3.009% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:44:58 PM | ZEC | UP | 1 sec | -0.210% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:44:23 PM | HYPE | DOWN | 36 sec | +0.668% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:44:07 PM | WTI | UP | 52 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:44:07 PM | BRENT | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 6:43:51 PM | NEAR | UP | 68 sec | -1.066% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:43:35 PM | SOL | UP | 85 sec | -0.857% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:43:15 PM | ETH | UP | 1.8 min | -0.695% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:42:59 PM | DOGE | UP | 2.0 min | -0.944% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:42:59 PM | XRP | UP | 2.0 min | -0.893% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:42:28 PM | BTC | UP | 2.5 min | -0.808% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:42:12 PM | BNB | UP | 2.8 min | -1.014% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:29:43 PM | BNB | UP | 16 sec | -0.300% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:29:22 PM | NEAR | UP | 38 sec | -0.774% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:28:53 PM | ETH | UP | 66 sec | -0.514% | 0¢ | ❌ Lost | $0.00 |
| 12/4 6:28:53 PM | XRP | UP | 66 sec | -0.569% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:28:37 PM | WTI | UP | 83 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 6:28:37 PM | BRENT | UP | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 6:28:37 PM | DOGE | UP | 83 sec | -0.716% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
