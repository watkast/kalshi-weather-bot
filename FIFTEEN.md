# 15-Minute 1¢ Study

*Updated Wed Dec 9, 12:39 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5501 finished bets | 1% | $204.45 | +34% | +3.72¢ | $80.00 / $124.45 |

*Expect about **76 buys a day** (~$11.46/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5253 | $102.70 | +18% |
| Volatility model ≥ 2%, hold to the close | 10349 | -$23.30 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5501 | -$54.80 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77031 | 76980 | 277 (0%) | 1.07% | -$5,420.50 (-58%) | Hold to the close: -$5,420.50 (-58%) |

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
| Volatility model | 45395 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45395 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45395 | 7.9% | 0.4% (181) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45395 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10349 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5501 | 57 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3179 | 35 | +66% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8610 | 65 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5253 | 47 | +18% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3414 | 31 | +33% | -65% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18655 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12979 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8577 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45607 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18270 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13103 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76980 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,420.50 | -58% | — |
| Sell at 2¢ | 3209 | 4% | -$8,142.16 | -88% | 47 sec |
| Sell at 3¢ | 2152 | 3% | -$8,137.22 | -88% | 49 sec |
| Sell at 5¢ | 1446 | 2% | -$8,008.60 | -86% | 63 sec |
| Sell at 10¢ | 872 | 1% | -$7,722.18 | -83% | 65 sec |
| Sell at 25¢ | 470 | 1% | -$7,140.80 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,489.00 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4165 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25064 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19021 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28717 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5101 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5090 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5081 | 21 | 5% | 2% | -46% | -87% | -86% |
| DOGE | 5079 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5074 | 23 | 5% | 2% | -41% | -86% | -85% |
| ETH | 5068 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5039 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5038 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5037 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2680 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2666 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2615 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2375 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2334 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2280 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2242 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2228 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2217 | 11 | 3% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2145 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1819 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1709 | 1 | 2% | 1% | -95% | -96% | -96% |
| BRENT | 1330 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 596 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 573 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 184 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39092 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37888 | 132 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6338 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7004 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10987 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14498 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6765 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19096 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18729 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,248 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/9 12:29:59 AM | EURUSD | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:29:59 AM | BRENT | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:29:59 AM | PALLADIUM | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:29:59 AM | SOL | DOWN | 1 sec | +0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:29:59 AM | BTC | DOWN | 1 sec | +0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:29:59 AM | USDMXN | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:29:59 AM | USDCAD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:29:59 AM | SILVER | DOWN | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:29:13 AM | DOGE | DOWN | 47 sec | +0.248% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:29:13 AM | NEAR | DOWN | 47 sec | +0.320% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:29:13 AM | WTI | DOWN | 47 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:28:57 AM | XRP | DOWN | 63 sec | +0.327% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:28:57 AM | PLATINUM | DOWN | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:28:57 AM | BNB | DOWN | 63 sec | +0.076% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:28:41 AM | ETH | DOWN | 79 sec | +0.227% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:28:41 AM | AUDUSD | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:28:05 AM | HYPE | DOWN | 1.9 min | +0.402% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:27:18 AM | ZEC | DOWN | 2.7 min | +0.625% | 2¢ | ❌ Lost | -$0.15 |
| 12/9 12:26:44 AM | NATGAS | UP | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:14:12 AM | NATGAS | UP | 47 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:13:06 AM | USDJPY | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:12:50 AM | GOLD | DOWN | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:12:34 AM | EURUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:12:34 AM | GBPUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:12:17 AM | USDMXN | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:12:17 AM | SILVER | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:10:19 AM | WTI | DOWN | 4.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:10:05 AM | BRENT | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:09:31 AM | PLATINUM | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:09:15 AM | COPPER | DOWN | 5.7 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
