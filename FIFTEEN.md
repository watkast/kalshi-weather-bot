# 15-Minute 1¢ Study

*Updated Sun Dec 6, 5:19 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5406 finished bets | 1% | $211.95 | +36% | +3.92¢ | $84.65 / $127.30 |

*Expect about **78 buys a day** (~$11.63/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5145 | $97.85 | +18% |
| Volatility model ≥ 2%, hold to the close | 10130 | -$0.50 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5406 | -$47.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74826 | 74775 | 274 (0%) | 1.07% | -$5,198.50 (-58%) | Hold to the close: -$5,198.50 (-58%) |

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
| Volatility model | 44380 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44380 | 4.4% | 0.4% (178) | -676% | ❌ Worse |
| Mean-reversion model | 44380 | 7.9% | 0.4% (178) | -796% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44380 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10130 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5406 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3118 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8446 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5145 | 46 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3339 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18209 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12673 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8384 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44592 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17642 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12541 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74775 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,198.50 | -58% | — |
| Sell at 2¢ | 3105 | 4% | -$7,905.20 | -88% | 47 sec |
| Sell at 3¢ | 2077 | 3% | -$7,902.47 | -87% | 49 sec |
| Sell at 5¢ | 1400 | 2% | -$7,774.50 | -86% | 63 sec |
| Sell at 10¢ | 846 | 1% | -$7,492.24 | -83% | 65 sec |
| Sell at 25¢ | 459 | 1% | -$6,913.21 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,252.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4011 | 19 | 11% | 4% | -55% | -81% | -83% |
| 2–5 min | 24345 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18487 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27919 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4991 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4975 | 17 | 5% | 2% | -55% | -89% | -88% |
| SOL | 4970 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4963 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4961 | 23 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4955 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4928 | 25 | 5% | 2% | -30% | -86% | -88% |
| XRP | 4925 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4924 | 20 | 5% | 2% | -46% | -86% | -86% |
| WTI | 2594 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2583 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2529 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2295 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2251 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2189 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2172 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2153 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2132 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2079 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1735 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1625 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1258 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 140 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38047 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36728 | 132 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6270 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6903 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10819 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14071 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6514 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18215 | 77 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20405 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,288 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 5:14:42 PM | GBPUSD | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:14:42 PM | ZEC | DOWN | 18 sec | +0.127% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:14:05 PM | SOL | DOWN | 55 sec | +0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/6 5:14:05 PM | ETH | DOWN | 55 sec | +0.128% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:14:05 PM | NEAR | DOWN | 55 sec | +0.232% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:14:05 PM | NATGAS | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:13:49 PM | EURUSD | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:13:15 PM | HYPE | UP | 1.7 min | -0.469% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:12:27 PM | COPPER | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:12:27 PM | PLATINUM | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:12:06 PM | BNB | DOWN | 2.9 min | +0.310% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:12:06 PM | BTC | DOWN | 2.9 min | +0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:11:50 PM | GOLD | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:11:50 PM | XRP | DOWN | 3.2 min | +0.481% | 0¢ | ❌ Lost | $0.00 |
| 12/6 5:11:34 PM | AUDUSD | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:11:34 PM | DOGE | DOWN | 3.4 min | +0.518% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:11:03 PM | USDCAD | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:10:31 PM | WTI | DOWN | 4.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:10:15 PM | BRENT | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:10:15 PM | PALLADIUM | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:10:15 PM | SILVER | DOWN | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 4:59:49 PM | WTI | UP | 11 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 4:59:49 PM | NATGAS | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 4:59:49 PM | BRENT | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 4:59:49 PM | ZEC | UP | 11 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/6 4:59:33 PM | NEAR | DOWN | 27 sec | +0.035% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 4:59:18 PM | USDMXN | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 4:59:18 PM | PLATINUM | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 4:57:51 PM | COPPER | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 4:57:32 PM | ETH | DOWN | 2.5 min | +0.272% | 3¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
