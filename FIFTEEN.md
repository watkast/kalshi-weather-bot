# 15-Minute 1¢ Study

*Updated Sun Nov 29, 4:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5183 finished bets | 1% | $193.50 | +34% | +3.73¢ | $97.85 / $95.65 |

*Expect about **83 buys a day** (~$12.40/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4915 | $94.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 9644 | $2.90 | +0% |
| Momentum model ≥ 2%, hold to the close | 8032 | -$54.70 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70572 | 70535 | 262 (0%) | 1.07% | -$4,854.40 (-57%) | Hold to the close: -$4,854.40 (-57%) |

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
| Volatility model | 41952 | 4.6% | 0.4% (170) | -662% | ❌ Worse |
| Momentum model | 41952 | 4.5% | 0.4% (170) | -685% | ❌ Worse |
| Mean-reversion model | 41952 | 7.9% | 0.4% (170) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 41952 | 170 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9644 | 82 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5183 | 54 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3009 | 33 | +63% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8032 | 61 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4915 | 44 | +18% | -73% | -73% | -70% |
| Momentum model ≥ 10% | 3204 | 29 | +31% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17168 | 115 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 11960 | 94 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 7934 | 67 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42164 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16668 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11703 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70535 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 262 | 0% | -$4,854.40 | -57% | — |
| Sell at 2¢ | 2896 | 4% | -$7,447.44 | -87% | 47 sec |
| Sell at 3¢ | 1946 | 3% | -$7,441.46 | -87% | 48 sec |
| Sell at 5¢ | 1317 | 2% | -$7,316.35 | -86% | 62 sec |
| Sell at 10¢ | 810 | 1% | -$7,027.30 | -82% | 65 sec |
| Sell at 25¢ | 436 | 1% | -$6,491.24 | -76% | 80 sec |
| Sell at 50¢ | 277 | 0% | -$5,882.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3685 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 22873 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17515 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26449 | 67 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4722 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4704 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4701 | 20 | 4% | 2% | -45% | -86% | -86% |
| DOGE | 4692 | 14 | 5% | 2% | -61% | -86% | -86% |
| BNB | 4692 | 22 | 5% | 2% | -40% | -86% | -85% |
| ETH | 4684 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4662 | 25 | 5% | 2% | -26% | -86% | -88% |
| XRP | 4654 | 16 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4653 | 18 | 5% | 2% | -49% | -85% | -86% |
| GOLD | 2456 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2452 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2406 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2173 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2137 | 7 | 3% | 1% | -69% | -91% | -90% |
| GBPUSD | 2080 | 8 | 2% | 1% | -64% | -96% | -96% |
| COPPER | 2061 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2032 | 6 | 2% | 1% | -72% | -97% | -96% |
| NATGAS | 2024 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1963 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1608 | 7 | 2% | 1% | -59% | -90% | -90% |
| USDCAD | 1507 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1133 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 70 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 35892 | 136 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34643 | 126 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6118 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6707 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10461 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13269 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5594 | 25 | 7% | 3% | -53% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16881 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16746 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17368 | 76 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 19540 | 52 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,203 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/29 4:14:14 PM | AUDUSD | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:13:39 PM | EURUSD | DOWN | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:13:23 PM | ZEC | UP | 1.6 min | -0.576% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:13:23 PM | BRENT | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:13:07 PM | NATGAS | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:13:07 PM | WTI | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:13:07 PM | USDJPY | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:12:16 PM | NEAR | UP | 2.7 min | -0.641% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:12:16 PM | XRP | UP | 2.7 min | -0.463% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:12:16 PM | HYPE | UP | 2.7 min | -0.603% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:12:16 PM | GBPUSD | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:12:16 PM | USDCAD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 4:12:00 PM | DOGE | UP | 3.0 min | -0.585% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:11:44 PM | BNB | UP | 3.3 min | -0.474% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:09:44 PM | BTC | UP | 5.3 min | -0.642% | 2¢ | ❌ Lost | -$0.15 |
| 11/29 4:09:44 PM | SOL | UP | 5.3 min | -0.771% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 4:07:46 PM | ETH | UP | 7.2 min | -0.749% | 9¢ | ❌ Lost | -$0.15 |
| 11/29 3:59:43 PM | XRP | UP | 17 sec | -0.065% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:59:43 PM | BTC | DOWN | 17 sec | +0.017% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:59:43 PM | USDJPY | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:59:11 PM | ETH | DOWN | 49 sec | +0.067% | 0¢ | ❌ Lost | $0.00 |
| 11/29 3:59:11 PM | AUDUSD | UP | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:59:11 PM | EURUSD | UP | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:58:56 PM | DOGE | UP | 63 sec | -0.161% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:58:56 PM | GBPUSD | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:57:50 PM | ZEC | DOWN | 2.2 min | +0.322% | 2¢ | ❌ Lost | $0.00 |
| 11/29 3:57:50 PM | SOL | DOWN | 2.2 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:57:15 PM | HYPE | DOWN | 2.7 min | +0.419% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 3:44:57 PM | EURUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 3:44:57 PM | USDJPY | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
