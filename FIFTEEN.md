# 15-Minute 1¢ Study

*Updated Thu Dec 3, 4:28 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5312 finished bets | 1% | $208.15 | +36% | +3.92¢ | $90.50 / $117.65 |

*Expect about **80 buys a day** (~$12.04/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5026 | $97.50 | +18% |
| Volatility model ≥ 2%, hold to the close | 9886 | $2.10 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5312 | -$50.60 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72708 | 72653 | 267 (0%) | 1.07% | -$5,047.50 (-57%) | Hold to the close: -$5,047.50 (-57%) |

*In play or awaiting result: 10. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 42878 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42878 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42878 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42878 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9886 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5312 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3078 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8226 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5026 | 45 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3281 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17590 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12269 | 96 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8142 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43090 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17303 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12260 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72653 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,047.50 | -57% | — |
| Sell at 2¢ | 2985 | 4% | -$7,687.40 | -88% | 47 sec |
| Sell at 3¢ | 2013 | 3% | -$7,678.43 | -87% | 49 sec |
| Sell at 5¢ | 1359 | 2% | -$7,552.15 | -86% | 63 sec |
| Sell at 10¢ | 831 | 1% | -$7,262.89 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,703.93 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,071.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3823 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23549 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18034 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27234 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4826 | 22 | 5% | 2% | -39% | -88% | -87% |
| HYPE | 4806 | 16 | 5% | 2% | -57% | -89% | -88% |
| SOL | 4803 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4795 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4793 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4788 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4764 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4759 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4756 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2543 | 9 | 5% | 2% | -57% | -83% | -85% |
| WTI | 2535 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2489 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2257 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2218 | 7 | 2% | 1% | -71% | -91% | -91% |
| GBPUSD | 2152 | 8 | 3% | 1% | -65% | -96% | -95% |
| COPPER | 2135 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2117 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2090 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2045 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1697 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1583 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1209 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 588 | 2 | 3% | 1% | -68% | -79% | -77% |
| 30YRRATE | 551 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 539 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 534 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 120 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36936 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35717 | 128 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6224 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6830 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10680 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13605 | 59 | 7% | 3% | -50% | -86% | -85% |
| Over 0.5% | 5736 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17937 | 54 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,133 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/3 4:28:36 AM | ETH | DOWN | 84 sec | +0.276% | — | In play | — |
| 12/3 4:28:36 AM | HYPE | DOWN | 84 sec | +0.408% | — | In play | — |
| 12/3 4:28:18 AM | SOL | DOWN | 1.7 min | +0.468% | — | In play | — |
| 12/3 4:26:22 AM | AUDUSD | UP | 3.6 min | — | — | In play | — |
| 12/3 4:14:52 AM | ZEC | DOWN | 8 sec | +0.208% | 0¢ | ❌ Lost | $0.00 |
| 12/3 4:14:52 AM | ETH | DOWN | 8 sec | +0.141% | 0¢ | ❌ Lost | $0.00 |
| 12/3 4:14:52 AM | 30YRRATE | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:14:52 AM | NEAR | UP | 8 sec | -0.374% | 0¢ | ❌ Lost | $0.00 |
| 12/3 4:14:52 AM | BTC | UP | 8 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/3 4:14:20 AM | 10YRRATE | UP | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:14:04 AM | USDJPY | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:14:04 AM | 5YRRATE | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:14:04 AM | DOGE | UP | 55 sec | -0.305% | 0¢ | ❌ Lost | $0.00 |
| 12/3 4:14:04 AM | USDMXN | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:14:04 AM | EURUSD | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:14:04 AM | XRP | UP | 55 sec | -0.319% | 0¢ | ❌ Lost | $0.00 |
| 12/3 4:13:44 AM | NATGAS | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:13:28 AM | GOLD | DOWN | 1.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 4:13:28 AM | GBPUSD | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:13:12 AM | HYPE | UP | 1.8 min | -0.497% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 4:12:56 AM | BRENT | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:12:38 AM | SOL | UP | 2.4 min | -0.544% | 5¢ | ❌ Lost | -$0.15 |
| 12/3 4:11:51 AM | WTI | UP | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 4:10:56 AM | COPPER | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 4:10:07 AM | PLATINUM | UP | 4.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 4:09:51 AM | PALLADIUM | UP | 5.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:59:49 AM | GBPUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:59:49 AM | EURUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:59:33 AM | DOGE | UP | 26 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/3 3:59:33 AM | NEAR | DOWN | 26 sec | +0.244% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
