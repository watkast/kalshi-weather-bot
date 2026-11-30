# 15-Minute 1¢ Study

*Updated Sun Nov 29, 8:36 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5192 finished bets | 1% | $192.30 | +34% | +3.70¢ | $97.25 / $95.05 |

*Expect about **83 buys a day** (~$12.39/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4924 | $92.95 | +18% |
| Volatility model ≥ 2%, hold to the close | 9672 | -$1.00 | -0% |
| Momentum model ≥ 2%, hold to the close | 8049 | -$57.25 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70812 | 70775 | 262 (0%) | 1.07% | -$4,885.75 (-57%) | Hold to the close: -$4,885.75 (-57%) |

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
| Volatility model | 42059 | 4.6% | 0.4% (170) | -662% | ❌ Worse |
| Momentum model | 42059 | 4.5% | 0.4% (170) | -684% | ❌ Worse |
| Mean-reversion model | 42059 | 7.9% | 0.4% (170) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42059 | 170 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9672 | 82 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5192 | 54 | +34% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3011 | 33 | +63% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8049 | 61 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4924 | 44 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3209 | 29 | +31% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17235 | 115 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12014 | 94 | -13% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 7967 | 67 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42271 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16747 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11757 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70775 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 262 | 0% | -$4,885.75 | -57% | — |
| Sell at 2¢ | 2913 | 4% | -$7,474.37 | -87% | 47 sec |
| Sell at 3¢ | 1961 | 3% | -$7,466.96 | -87% | 49 sec |
| Sell at 5¢ | 1328 | 2% | -$7,340.55 | -86% | 63 sec |
| Sell at 10¢ | 814 | 1% | -$7,053.41 | -82% | 65 sec |
| Sell at 25¢ | 439 | 1% | -$6,512.66 | -76% | 80 sec |
| Sell at 50¢ | 279 | 0% | -$5,900.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3712 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 22975 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17561 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26514 | 67 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4734 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4716 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4713 | 20 | 5% | 2% | -45% | -86% | -86% |
| BNB | 4704 | 22 | 5% | 2% | -40% | -86% | -85% |
| DOGE | 4703 | 14 | 5% | 2% | -61% | -86% | -86% |
| ETH | 4696 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4674 | 25 | 5% | 2% | -26% | -86% | -88% |
| XRP | 4666 | 16 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4665 | 18 | 5% | 2% | -49% | -86% | -86% |
| GOLD | 2468 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2464 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2416 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2182 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2148 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2087 | 8 | 2% | 1% | -64% | -96% | -96% |
| COPPER | 2071 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2042 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2031 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1971 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1620 | 7 | 2% | 1% | -60% | -90% | -90% |
| USDCAD | 1516 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1144 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 75 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36002 | 136 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34773 | 126 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6119 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6712 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10481 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13314 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5630 | 25 | 7% | 3% | -53% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16881 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16746 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17513 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19635 | 52 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,207 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/29 8:29:48 PM | AUDUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 8:29:48 PM | USDJPY | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 8:29:48 PM | BRENT | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 8:29:48 PM | EURUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 8:29:31 PM | WTI | DOWN | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/29 8:29:15 PM | GOLD | UP | 45 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:28:59 PM | ZEC | UP | 61 sec | -0.207% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:28:59 PM | NEAR | UP | 61 sec | -0.324% | 0¢ | ❌ Lost | $0.00 |
| 11/29 8:28:42 PM | HYPE | DOWN | 77 sec | +0.350% | 0¢ | ❌ Lost | $0.00 |
| 11/29 8:28:42 PM | NATGAS | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 8:28:08 PM | XRP | UP | 1.9 min | -0.191% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:27:52 PM | BTC | UP | 2.1 min | -0.247% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:27:37 PM | BNB | UP | 2.4 min | -0.195% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:27:18 PM | DOGE | UP | 2.7 min | -0.252% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:27:02 PM | SOL | UP | 3.0 min | -0.302% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 8:27:02 PM | ETH | UP | 3.0 min | -0.289% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:51 PM | EURUSD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:51 PM | BTC | UP | 9 sec | +0.004% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:51 PM | USDCAD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:36 PM | SILVER | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:36 PM | HYPE | DOWN | 23 sec | +0.180% | 0¢ | ❌ Lost | $0.00 |
| 11/29 6:59:36 PM | NEAR | DOWN | 23 sec | +0.190% | 0¢ | ❌ Lost | $0.00 |
| 11/29 6:59:18 PM | GOLD | UP | 42 sec | — | 2¢ | ❌ Lost | $0.00 |
| 11/29 6:59:02 PM | BRENT | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:02 PM | USDJPY | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:02 PM | WTI | DOWN | 58 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 11/29 6:59:02 PM | NATGAS | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:57:23 PM | ETH | DOWN | 2.6 min | +0.202% | 79¢ | ❌ Lost | -$0.15 |
| 11/29 6:57:07 PM | AUDUSD | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 6:56:51 PM | BNB | DOWN | 3.1 min | +0.221% | 47¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
