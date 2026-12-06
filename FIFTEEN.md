# 15-Minute 1¢ Study

*Updated Sun Dec 6, 12:48 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5376 finished bets | 1% | $214.65 | +37% | +3.99¢ | $86.45 / $128.20 |

*Expect about **78 buys a day** (~$11.68/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5115 | $100.55 | +19% |
| Volatility model ≥ 2%, hold to the close | 10067 | $7.00 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5376 | -$44.60 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74462 | 74411 | 273 (0%) | 1.07% | -$5,173.05 (-58%) | Hold to the close: -$5,173.05 (-58%) |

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
| Volatility model | 44066 | 4.5% | 0.4% (177) | -653% | ❌ Worse |
| Momentum model | 44066 | 4.4% | 0.4% (177) | -676% | ❌ Worse |
| Mean-reversion model | 44066 | 7.9% | 0.4% (177) | -795% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44066 | 177 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10067 | 86 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5376 | 57 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3105 | 35 | +68% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8390 | 63 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5115 | 46 | +19% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3325 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18067 | 120 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12572 | 98 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8322 | 71 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44278 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74411 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 273 | 0% | -$5,173.05 | -58% | — |
| Sell at 2¢ | 3089 | 4% | -$7,869.91 | -87% | 47 sec |
| Sell at 3¢ | 2070 | 3% | -$7,865.75 | -87% | 49 sec |
| Sell at 5¢ | 1396 | 2% | -$7,737.65 | -86% | 63 sec |
| Sell at 10¢ | 844 | 1% | -$7,455.41 | -83% | 65 sec |
| Sell at 25¢ | 457 | 1% | -$6,880.38 | -76% | 80 sec |
| Sell at 50¢ | 292 | 0% | -$6,226.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3982 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24198 | 120 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18412 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27806 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4957 | 23 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4939 | 17 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4935 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4927 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4927 | 23 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4920 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4893 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4891 | 20 | 5% | 2% | -46% | -86% | -86% |
| XRP | 4889 | 17 | 4% | 2% | -56% | -88% | -88% |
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
| UP (bought YES) | 37861 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36550 | 131 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6252 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6883 | 29 | 3% | 1% | -31% | -89% | -88% |
| 0.1–0.2% | 10773 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13956 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6399 | 27 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18613 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17317 | 82 | 4% | 2% | -46% | -86% | -85% |
| Afternoon (12–6pm) | 18076 | 76 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20405 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,246 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 12:42:02 AM | NEAR | DOWN | 3.0 min | +0.546% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:41:46 AM | DOGE | DOWN | 3.2 min | +0.458% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:41:46 AM | SOL | DOWN | 3.2 min | +0.288% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:41:14 AM | HYPE | DOWN | 3.8 min | +0.712% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:40:43 AM | ETH | DOWN | 4.3 min | +0.489% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:40:43 AM | BNB | DOWN | 4.3 min | +0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:40:11 AM | BTC | DOWN | 4.8 min | +0.567% | 2¢ | ❌ Lost | -$0.15 |
| 12/6 12:39:55 AM | XRP | DOWN | 5.1 min | +0.646% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:38:21 AM | ZEC | DOWN | 6.7 min | +1.378% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:29:58 AM | BNB | DOWN | 2 sec | +0.005% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 12:29:42 AM | ZEC | UP | 18 sec | -0.304% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:29:27 AM | DOGE | UP | 32 sec | -0.183% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:29:27 AM | SOL | DOWN | 32 sec | +0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:29:10 AM | XRP | DOWN | 49 sec | +0.216% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:28:54 AM | BTC | UP | 65 sec | -0.262% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:28:54 AM | NEAR | UP | 65 sec | -0.390% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:26:58 AM | ETH | UP | 3.0 min | -0.522% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:24:17 AM | HYPE | DOWN | 5.7 min | +1.235% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:14:37 AM | NEAR | DOWN | 23 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:14:37 AM | ETH | DOWN | 23 sec | +0.083% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:14:37 AM | DOGE | DOWN | 23 sec | +0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:14:37 AM | XRP | DOWN | 23 sec | +0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:14:37 AM | BNB | DOWN | 23 sec | +0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/6 12:14:17 AM | BTC | DOWN | 43 sec | +0.156% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:14:17 AM | SOL | DOWN | 43 sec | +0.080% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 12:14:01 AM | HYPE | DOWN | 59 sec | +0.217% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 12:14:01 AM | ZEC | DOWN | 59 sec | +0.336% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 12:13:12 AM | ETH | UP | 1.8 min | -0.370% | 100¢ | ✅ Won | $13.85 |
| 12/6 12:13:12 AM | BNB | UP | 1.8 min | -0.271% | 100¢ | ✅ Won | $13.85 |
| 12/5 11:59:32 PM | SOL | UP | 27 sec | -0.112% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
