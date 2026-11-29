# 15-Minute 1¢ Study

*Updated Sun Nov 29, 3:56 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5183 finished bets | 1% | $193.50 | +34% | +3.73¢ | $97.85 / $95.65 |

*Expect about **83 buys a day** (~$12.41/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4915 | $94.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 9641 | $3.05 | +0% |
| Momentum model ≥ 2%, hold to the close | 8031 | -$54.55 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70544 | 70507 | 262 (0%) | 1.07% | -$4,850.80 (-57%) | Hold to the close: -$4,850.80 (-57%) |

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
| Volatility model | 41936 | 4.6% | 0.4% (170) | -662% | ❌ Worse |
| Momentum model | 41936 | 4.5% | 0.4% (170) | -685% | ❌ Worse |
| Mean-reversion model | 41936 | 7.9% | 0.4% (170) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 41936 | 170 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9641 | 82 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5183 | 54 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3009 | 33 | +63% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8031 | 61 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4915 | 44 | +18% | -73% | -73% | -70% |
| Momentum model ≥ 10% | 3204 | 29 | +31% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17159 | 115 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 11952 | 94 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 7931 | 67 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42148 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16665 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11694 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70507 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 262 | 0% | -$4,850.80 | -57% | — |
| Sell at 2¢ | 2895 | 4% | -$7,444.10 | -87% | 47 sec |
| Sell at 3¢ | 1945 | 3% | -$7,438.25 | -87% | 48 sec |
| Sell at 5¢ | 1316 | 2% | -$7,313.40 | -86% | 62 sec |
| Sell at 10¢ | 810 | 1% | -$7,023.70 | -82% | 65 sec |
| Sell at 25¢ | 436 | 1% | -$6,487.64 | -76% | 80 sec |
| Sell at 50¢ | 277 | 0% | -$5,879.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3682 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 22863 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17507 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26442 | 67 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4720 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4702 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4699 | 20 | 4% | 2% | -45% | -86% | -86% |
| BNB | 4691 | 22 | 5% | 2% | -40% | -86% | -85% |
| DOGE | 4690 | 14 | 5% | 2% | -61% | -86% | -86% |
| ETH | 4682 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4660 | 25 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 4652 | 18 | 5% | 2% | -49% | -85% | -86% |
| XRP | 4652 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2456 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2451 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2406 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2173 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2135 | 7 | 3% | 1% | -69% | -91% | -90% |
| GBPUSD | 2078 | 8 | 2% | 1% | -64% | -96% | -95% |
| COPPER | 2061 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2030 | 6 | 2% | 1% | -72% | -97% | -96% |
| NATGAS | 2023 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1963 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1606 | 7 | 2% | 1% | -59% | -90% | -90% |
| USDCAD | 1506 | 1 | 3% | 1% | -94% | -96% | -96% |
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
| UP (bought YES) | 35873 | 136 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34634 | 126 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6117 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6705 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10459 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13265 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5587 | 25 | 7% | 3% | -53% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16881 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16746 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17340 | 76 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 19540 | 52 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,201 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/29 3:44:57 PM | EURUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:44:57 PM | USDJPY | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:44:41 PM | USDCAD | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:44:05 PM | BNB | UP | 55 sec | -0.118% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:43:49 PM | AUDUSD | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:43:34 PM | SOL | UP | 85 sec | -0.148% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:43:15 PM | XRP | UP | 1.7 min | -0.215% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:42:43 PM | ETH | UP | 2.3 min | -0.259% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:42:43 PM | HYPE | UP | 2.3 min | -0.306% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:42:27 PM | DOGE | UP | 2.5 min | -0.348% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:41:52 PM | BTC | UP | 3.1 min | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:41:36 PM | NEAR | UP | 3.4 min | -0.562% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:40:29 PM | ZEC | UP | 4.5 min | -0.701% | 1¢ | ❌ Lost | -$0.15 |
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

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
