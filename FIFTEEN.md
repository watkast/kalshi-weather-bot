# 15-Minute 1¢ Study

*Updated Sun Nov 29, 3:35 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5182 finished bets | 1% | $193.65 | +34% | +3.74¢ | $97.85 / $95.80 |

*Expect about **83 buys a day** (~$12.41/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4915 | $94.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 9638 | $3.50 | +0% |
| Momentum model ≥ 2%, hold to the close | 8030 | -$54.40 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70531 | 70494 | 262 (0%) | 1.07% | -$4,848.85 (-57%) | Hold to the close: -$4,848.85 (-57%) |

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
| Volatility model | 41927 | 4.6% | 0.4% (170) | -662% | ❌ Worse |
| Momentum model | 41927 | 4.5% | 0.4% (170) | -685% | ❌ Worse |
| Mean-reversion model | 41927 | 7.9% | 0.4% (170) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 41927 | 170 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9638 | 82 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5182 | 54 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3009 | 33 | +63% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8030 | 61 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4915 | 44 | +18% | -73% | -73% | -70% |
| Momentum model ≥ 10% | 3204 | 29 | +31% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17153 | 115 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 11947 | 94 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 7929 | 67 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42139 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16665 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11690 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70494 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 262 | 0% | -$4,848.85 | -57% | — |
| Sell at 2¢ | 2895 | 4% | -$7,442.15 | -87% | 47 sec |
| Sell at 3¢ | 1945 | 3% | -$7,436.30 | -87% | 48 sec |
| Sell at 5¢ | 1316 | 2% | -$7,311.45 | -86% | 62 sec |
| Sell at 10¢ | 810 | 1% | -$7,021.75 | -82% | 65 sec |
| Sell at 25¢ | 436 | 1% | -$6,485.69 | -76% | 80 sec |
| Sell at 50¢ | 277 | 0% | -$5,877.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3682 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 22857 | 117 | 7% | 3% | -49% | -86% | -86% |
| 1–2 min | 17504 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26438 | 67 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4719 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4701 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4698 | 20 | 4% | 2% | -45% | -86% | -86% |
| BNB | 4690 | 22 | 5% | 2% | -40% | -86% | -85% |
| DOGE | 4689 | 14 | 5% | 2% | -61% | -86% | -86% |
| ETH | 4681 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4659 | 25 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 4651 | 18 | 5% | 2% | -49% | -85% | -86% |
| XRP | 4651 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2456 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2451 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2406 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2173 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2134 | 7 | 3% | 1% | -69% | -91% | -90% |
| GBPUSD | 2078 | 8 | 2% | 1% | -64% | -96% | -95% |
| COPPER | 2061 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2029 | 6 | 2% | 1% | -72% | -97% | -96% |
| NATGAS | 2023 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1963 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1605 | 7 | 2% | 1% | -59% | -90% | -90% |
| USDCAD | 1505 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1132 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 70 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 35861 | 136 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34633 | 126 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6117 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6705 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10457 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13260 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5585 | 25 | 7% | 3% | -53% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16881 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16746 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17327 | 76 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 19540 | 52 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,199 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/29 3:29:59 PM | USDJPY | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:29:59 PM | USDCAD | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:29:24 PM | SOL | UP | 35 sec | -0.096% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:29:24 PM | NEAR | UP | 35 sec | -0.171% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:29:24 PM | HYPE | DOWN | 35 sec | +0.090% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:29:08 PM | AUDUSD | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:28:52 PM | DOGE | DOWN | 67 sec | +0.111% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:28:36 PM | ZEC | DOWN | 84 sec | +0.333% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:28:36 PM | BNB | DOWN | 84 sec | +0.117% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:28:36 PM | XRP | DOWN | 84 sec | +0.194% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:28:17 PM | ETH | DOWN | 1.7 min | +0.133% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:28:01 PM | BTC | DOWN | 2.0 min | +0.137% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:13:50 PM | HYPE | UP | 70 sec | -0.256% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:13:13 PM | BNB | UP | 1.8 min | -0.253% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:13:13 PM | DOGE | UP | 1.8 min | -0.320% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:13:13 PM | NEAR | UP | 1.8 min | -0.492% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:13:13 PM | BTC | UP | 1.8 min | -0.229% | 1¢ | ❌ Lost | $0.00 |
| 11/29 3:12:41 PM | XRP | UP | 2.3 min | -0.397% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:12:26 PM | ETH | UP | 2.5 min | -0.394% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:11:19 PM | ZEC | UP | 3.7 min | -0.746% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:11:01 PM | SOL | UP | 4.0 min | -0.514% | 5¢ | ❌ Lost | -$0.15 |
| 11/29 2:59:37 PM | ZEC | DOWN | 23 sec | +0.277% | 0¢ | ❌ Lost | $0.00 |
| 11/29 2:59:37 PM | HYPE | UP | 23 sec | -0.082% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 2:59:18 PM | XRP | DOWN | 41 sec | +0.118% | 0¢ | ❌ Lost | $0.00 |
| 11/29 2:59:18 PM | NEAR | DOWN | 41 sec | +0.031% | 0¢ | ❌ Lost | $0.00 |
| 11/29 2:59:02 PM | BNB | DOWN | 57 sec | +0.089% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 2:58:46 PM | DOGE | DOWN | 73 sec | +0.090% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 2:58:30 PM | SOL | DOWN | 1.5 min | +0.154% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 2:58:11 PM | BTC | DOWN | 1.8 min | +0.169% | 0¢ | ❌ Lost | $0.00 |
| 11/29 2:57:55 PM | ETH | DOWN | 2.1 min | +0.211% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
