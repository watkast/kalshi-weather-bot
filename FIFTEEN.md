# 15-Minute 1¢ Study

*Updated Fri Dec 4, 4:33 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5324 finished bets | 1% | $206.65 | +36% | +3.88¢ | $89.75 / $116.90 |

*Expect about **79 buys a day** (~$11.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5043 | $95.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 9927 | $10.85 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5324 | -$52.10 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73214 | 73163 | 269 (0%) | 1.07% | -$5,084.60 (-57%) | Hold to the close: -$5,084.60 (-57%) |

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
| Volatility model | 43090 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 43090 | 4.5% | 0.4% (173) | -687% | ❌ Worse |
| Mean-reversion model | 43090 | 7.9% | 0.4% (173) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43090 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9927 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5324 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3082 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8258 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5043 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3288 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17683 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12330 | 97 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8184 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43302 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17451 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12410 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73163 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,084.60 | -57% | — |
| Sell at 2¢ | 3010 | 4% | -$7,746.00 | -88% | 47 sec |
| Sell at 3¢ | 2031 | 3% | -$7,736.51 | -87% | 49 sec |
| Sell at 5¢ | 1373 | 2% | -$7,608.15 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,322.75 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,762.41 | -76% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,115.35 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3892 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23710 | 119 | 7% | 3% | -51% | -86% | -86% |
| 1–2 min | 18133 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27415 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4850 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4831 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4826 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4818 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4817 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4811 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4786 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4783 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4780 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2564 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2555 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2507 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2275 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2237 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2171 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2154 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2135 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2106 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2062 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1718 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1604 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1228 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 600 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 562 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 549 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 544 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 129 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37220 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35943 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6229 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6843 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10699 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13667 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5849 | 26 | 7% | 3% | -53% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18428 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,112 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 4:29:36 AM | BNB | UP | 24 sec | -0.193% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | PLATINUM | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | PALLADIUM | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:36 AM | ZEC | UP | 24 sec | -0.473% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:29:36 AM | 2YRRATE | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:16 AM | 5YRRATE | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:16 AM | SOL | UP | 44 sec | -0.236% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:29:16 AM | HYPE | UP | 44 sec | -0.246% | 0¢ | ❌ Lost | $0.00 |
| 12/4 4:29:00 AM | SILVER | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:00 AM | 10YRRATE | UP | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:29:00 AM | 30YRRATE | UP | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:28:44 AM | COPPER | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:28:44 AM | DOGE | UP | 76 sec | -0.254% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:28:29 AM | ETH | UP | 1.5 min | -0.273% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:28:29 AM | NEAR | UP | 1.5 min | -0.649% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:55 AM | BTC | UP | 2.1 min | -0.424% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:55 AM | AUDUSD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:39 AM | WTI | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:39 AM | BRENT | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:23 AM | USDCAD | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:23 AM | USDJPY | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:27:23 AM | USDMXN | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:25:26 AM | GOLD | DOWN | 4.5 min | — | 9¢ | ❌ Lost | -$0.15 |
| 12/4 4:25:26 AM | GBPUSD | DOWN | 4.5 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/4 4:25:26 AM | EURUSD | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:24:02 AM | XRP | DOWN | 6.0 min | +0.811% | 6¢ | ❌ Lost | -$0.15 |
| 12/4 4:14:47 AM | 5YRRATE | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:14:47 AM | 2YRRATE | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:14:31 AM | GBPUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 4:14:31 AM | WTI | DOWN | 28 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
