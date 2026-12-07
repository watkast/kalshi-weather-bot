# 15-Minute 1¢ Study

*Updated Mon Dec 7, 11:54 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| Volatility model ≥ 2%, hold to the close | 10213 | -$10.85 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5433 | -$50.15 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75790 | 75730 | 274 (0%) | 1.07% | -$5,315.05 (-58%) | Hold to the close: -$5,315.05 (-58%) |

*In play or awaiting result: 15. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 44815 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44815 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44815 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44815 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10213 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5433 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3132 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8509 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5175 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3358 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18382 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12777 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8444 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45027 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17931 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12772 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75730 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,315.05 | -58% | — |
| Sell at 2¢ | 3145 | 4% | -$8,011.35 | -88% | 47 sec |
| Sell at 3¢ | 2103 | 3% | -$8,008.88 | -88% | 49 sec |
| Sell at 5¢ | 1415 | 2% | -$7,881.30 | -86% | 63 sec |
| Sell at 10¢ | 856 | 1% | -$7,595.69 | -83% | 65 sec |
| Sell at 25¢ | 463 | 1% | -$7,016.52 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,361.80 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4074 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24680 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18737 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28226 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5036 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5025 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5018 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 5012 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5010 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5002 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4977 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4974 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4973 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2633 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2620 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2567 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2332 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2288 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2227 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2204 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2183 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2170 | 11 | 3% | 1% | -53% | -78% | -78% |
| PALLADIUM | 2113 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1771 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1660 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1292 | 2 | 2% | 1% | -86% | -97% | -97% |
| 10YRRATE | 612 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 576 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 558 | 4 | 4% | 2% | -33% | -60% | -60% |
| 5YRRATE | 556 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 185 | 1 | 3% | 1% | -50% | -94% | -96% |
| USDMXN | 156 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38505 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37225 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6288 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6923 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10867 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14259 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6675 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18787 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17825 | 82 | 5% | 2% | -47% | -86% | -86% |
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
| 12/7 11:54:36 AM | BNB | UP | 5.4 min | -0.487% | — | In play | — |
| 12/7 11:54:36 AM | USDCAD | DOWN | 5.4 min | — | — | In play | — |
| 12/7 11:54:20 AM | ETH | UP | 5.7 min | -0.522% | — | In play | — |
| 12/7 11:54:20 AM | NEAR | UP | 5.7 min | -1.124% | — | In play | — |
| 12/7 11:54:05 AM | GOLD | UP | 5.9 min | — | — | In play | — |
| 12/7 11:54:05 AM | DOGE | UP | 5.9 min | -0.567% | — | In play | — |
| 12/7 11:54:05 AM | SILVER | UP | 5.9 min | — | — | In play | — |
| 12/7 11:53:15 AM | SOL | UP | 6.8 min | -0.739% | — | In play | — |
| 12/7 11:52:24 AM | ZEC | UP | 7.6 min | -2.297% | — | In play | — |
| 12/7 11:44:46 AM | PALLADIUM | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | 30YRRATE | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | BRENT | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:44:46 AM | NEAR | UP | 14 sec | -0.212% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:44:01 AM | DOGE | UP | 59 sec | -0.300% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:44:01 AM | PLATINUM | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:43:45 AM | AUDUSD | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:43:11 AM | INX | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:42:23 AM | SILVER | DOWN | 2.6 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:42:23 AM | EURUSD | DOWN | 2.6 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/7 11:42:23 AM | COPPER | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:42:23 AM | NATGAS | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:42:03 AM | HYPE | UP | 3.0 min | -0.550% | 2¢ | ❌ Lost | -$0.15 |
| 12/7 11:42:03 AM | GOLD | DOWN | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:41:47 AM | ETH | UP | 3.2 min | -0.339% | 7¢ | ❌ Lost | -$0.15 |
| 12/7 11:41:47 AM | GBPUSD | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:41:16 AM | BTC | UP | 3.7 min | -0.551% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:41:16 AM | SOL | UP | 3.7 min | -0.523% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:40:57 AM | ZEC | UP | 4.0 min | -0.883% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:40:25 AM | BNB | UP | 4.6 min | -0.480% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:39:35 AM | XRP | UP | 5.4 min | -0.749% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
