# 15-Minute 1¢ Study

*Updated Mon Dec 7, 12:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5433 finished bets | 1% | $209.10 | +36% | +3.85¢ | $83.75 / $125.35 |

*Expect about **77 buys a day** (~$11.56/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5175 | $94.55 | +17% |
| Volatility model ≥ 2%, hold to the close | 10214 | -$11.00 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5433 | -$50.15 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75804 | 75753 | 274 (0%) | 1.07% | -$5,318.50 (-58%) | Hold to the close: -$5,318.50 (-58%) |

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
| Volatility model | 44824 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44824 | 4.4% | 0.4% (178) | -676% | ❌ Worse |
| Mean-reversion model | 44824 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44824 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10214 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5433 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3132 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8509 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5175 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3358 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18389 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12783 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8446 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45036 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17939 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12778 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75753 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,318.50 | -58% | — |
| Sell at 2¢ | 3145 | 4% | -$8,014.80 | -88% | 47 sec |
| Sell at 3¢ | 2103 | 3% | -$8,012.33 | -88% | 49 sec |
| Sell at 5¢ | 1415 | 2% | -$7,884.75 | -86% | 63 sec |
| Sell at 10¢ | 856 | 1% | -$7,599.14 | -83% | 65 sec |
| Sell at 25¢ | 463 | 1% | -$7,019.97 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,365.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4083 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24688 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18742 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28227 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5037 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5026 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5019 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 5013 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5011 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5003 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4978 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4975 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4974 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2634 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2621 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2568 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2333 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2289 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2228 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2205 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2184 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2171 | 11 | 3% | 1% | -53% | -78% | -78% |
| PALLADIUM | 2114 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1772 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1661 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1293 | 2 | 2% | 1% | -86% | -97% | -97% |
| 10YRRATE | 612 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 576 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 558 | 4 | 4% | 2% | -33% | -60% | -60% |
| 5YRRATE | 556 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 186 | 1 | 3% | 1% | -50% | -94% | -96% |
| USDMXN | 156 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38525 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37228 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6288 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6923 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10867 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14262 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6681 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18787 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17848 | 82 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20845 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,268 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/7 11:59:14 AM | NATGAS | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:58:42 AM | BRENT | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:58:42 AM | EURUSD | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:58:23 AM | USDJPY | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:58:07 AM | PALLADIUM | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:58:07 AM | WTI | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:57:34 AM | AUDUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:56:44 AM | HYPE | UP | 3.3 min | -0.573% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:56:27 AM | GBPUSD | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:56:09 AM | PLATINUM | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:56:09 AM | XRP | UP | 3.8 min | -0.428% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:56:09 AM | INX | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:55:37 AM | BTC | UP | 4.4 min | -0.483% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:55:21 AM | COPPER | UP | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:36 AM | BNB | UP | 5.4 min | -0.487% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:36 AM | USDCAD | DOWN | 5.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:20 AM | ETH | UP | 5.7 min | -0.522% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:20 AM | NEAR | UP | 5.7 min | -1.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:05 AM | GOLD | UP | 5.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:05 AM | DOGE | UP | 5.9 min | -0.567% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:54:05 AM | SILVER | UP | 5.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:53:15 AM | SOL | UP | 6.8 min | -0.739% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:52:24 AM | ZEC | UP | 7.6 min | -2.297% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | PALLADIUM | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | 30YRRATE | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | BRENT | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | NEAR | UP | 14 sec | -0.212% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:44:01 AM | DOGE | UP | 59 sec | -0.300% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:44:01 AM | PLATINUM | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:43:45 AM | AUDUSD | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
