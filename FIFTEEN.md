# 15-Minute 1¢ Study

*Updated Sat Dec 5, 2:50 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5355 finished bets | 1% | $203.20 | +35% | +3.79¢ | $87.65 / $115.55 |

*Expect about **78 buys a day** (~$11.71/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5089 | $89.10 | +16% |
| Volatility model ≥ 2%, hold to the close | 10017 | -$1.00 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5355 | -$55.55 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74158 | 74107 | 269 (0%) | 1.07% | -$5,197.40 (-58%) | Hold to the close: -$5,197.40 (-58%) |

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
| Volatility model | 43762 | 4.5% | 0.4% (173) | -662% | ❌ Worse |
| Momentum model | 43762 | 4.4% | 0.4% (173) | -686% | ❌ Worse |
| Mean-reversion model | 43762 | 7.9% | 0.4% (173) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43762 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10017 | 85 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5355 | 56 | +35% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3097 | 34 | +64% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8353 | 62 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5089 | 45 | +16% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3310 | 30 | +32% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17953 | 118 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12502 | 97 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8279 | 70 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43974 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74107 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,197.40 | -58% | — |
| Sell at 2¢ | 3072 | 4% | -$7,842.68 | -87% | 47 sec |
| Sell at 3¢ | 2058 | 3% | -$7,838.78 | -87% | 49 sec |
| Sell at 5¢ | 1387 | 2% | -$7,711.85 | -86% | 63 sec |
| Sell at 10¢ | 838 | 1% | -$7,431.62 | -83% | 65 sec |
| Sell at 25¢ | 451 | 1% | -$6,868.59 | -77% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,228.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3963 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24074 | 119 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18353 | 61 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 27704 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4923 | 22 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 4905 | 17 | 5% | 2% | -55% | -89% | -88% |
| SOL | 4901 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4894 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4892 | 22 | 5% | 2% | -42% | -86% | -86% |
| ETH | 4887 | 19 | 7% | 3% | -51% | -82% | -82% |
| BTC | 4859 | 25 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 4857 | 19 | 5% | 2% | -49% | -86% | -86% |
| XRP | 4856 | 17 | 4% | 2% | -55% | -88% | -88% |
| WTI | 2590 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2183 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2129 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1619 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1254 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 139 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37719 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36388 | 130 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6238 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6854 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10734 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13843 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6290 | 26 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18584 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17317 | 82 | 4% | 2% | -46% | -86% | -85% |
| Afternoon (12–6pm) | 17960 | 76 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20246 | 55 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,193 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/5 2:44:15 PM | BNB | DOWN | 45 sec | +0.110% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:44:15 PM | ETH | DOWN | 45 sec | +0.143% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:43:59 PM | XRP | DOWN | 61 sec | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:43:59 PM | BTC | DOWN | 61 sec | +0.335% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:43:28 PM | NEAR | DOWN | 1.5 min | +0.775% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:42:54 PM | SOL | DOWN | 2.1 min | +0.422% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:42:38 PM | DOGE | DOWN | 2.4 min | +0.518% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:40:47 PM | HYPE | DOWN | 4.2 min | +0.741% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:39:35 PM | ZEC | DOWN | 5.4 min | +1.954% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:27:34 PM | XRP | DOWN | 2.4 min | +0.665% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:27:34 PM | BTC | DOWN | 2.4 min | +0.539% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:27:34 PM | BNB | DOWN | 2.4 min | +0.459% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:27:14 PM | ETH | DOWN | 2.8 min | +0.527% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 2:27:14 PM | HYPE | DOWN | 2.8 min | +0.639% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 2:26:42 PM | SOL | DOWN | 3.3 min | +0.592% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:25:37 PM | DOGE | DOWN | 4.4 min | +0.557% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:25:02 PM | ZEC | DOWN | 5.0 min | +1.497% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:24:46 PM | NEAR | DOWN | 5.2 min | +1.213% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:14:30 PM | ZEC | DOWN | 30 sec | +0.387% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:14:30 PM | SOL | DOWN | 30 sec | +0.264% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:14:30 PM | HYPE | DOWN | 30 sec | +0.336% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:13:56 PM | BTC | DOWN | 64 sec | +0.312% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:13:40 PM | NEAR | DOWN | 80 sec | +0.486% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 2:13:06 PM | DOGE | DOWN | 1.9 min | +0.357% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:12:50 PM | BNB | DOWN | 2.2 min | +0.443% | 0¢ | ❌ Lost | $0.00 |
| 12/5 2:12:34 PM | XRP | DOWN | 2.4 min | +0.506% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 2:10:57 PM | ETH | DOWN | 4.0 min | +0.670% | 4¢ | ❌ Lost | -$0.15 |
| 12/5 1:59:51 PM | BTC | DOWN | 9 sec | +0.086% | 0¢ | ❌ Lost | $0.00 |
| 12/5 1:59:51 PM | DOGE | UP | 9 sec | -0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/5 1:59:35 PM | NEAR | DOWN | 25 sec | -0.015% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
