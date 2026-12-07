# 15-Minute 1¢ Study

*Updated Mon Dec 7, 10:08 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5430 finished bets | 1% | $209.55 | +36% | +3.86¢ | $83.90 / $125.65 |

*Expect about **77 buys a day** (~$11.57/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5174 | $94.70 | +17% |
| Volatility model ≥ 2%, hold to the close | 10201 | -$9.20 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5430 | -$49.70 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75641 | 75590 | 274 (0%) | 1.07% | -$5,296.90 (-58%) | Hold to the close: -$5,296.90 (-58%) |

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
| Volatility model | 44754 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44754 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44754 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44754 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10201 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5430 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3131 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8506 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5174 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3357 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18348 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12755 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8432 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44966 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17891 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12733 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75590 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,296.90 | -58% | — |
| Sell at 2¢ | 3129 | 4% | -$7,997.36 | -88% | 47 sec |
| Sell at 3¢ | 2092 | 3% | -$7,995.02 | -88% | 49 sec |
| Sell at 5¢ | 1408 | 2% | -$7,867.70 | -86% | 63 sec |
| Sell at 10¢ | 851 | 1% | -$7,584.09 | -83% | 65 sec |
| Sell at 25¢ | 463 | 1% | -$6,998.37 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,343.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4059 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24614 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18707 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28197 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5030 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5018 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5011 | 20 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5005 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5003 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4995 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4971 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4967 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4966 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2627 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2613 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2560 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2328 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2282 | 7 | 3% | 1% | -71% | -92% | -91% |
| GBPUSD | 2221 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2199 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2178 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2168 | 11 | 3% | 1% | -53% | -78% | -78% |
| PALLADIUM | 2109 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1766 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1655 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1287 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 610 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 573 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 558 | 4 | 4% | 2% | -33% | -60% | -60% |
| 5YRRATE | 555 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 180 | 1 | 3% | 1% | -48% | -94% | -96% |
| USDMXN | 155 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38446 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37144 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6287 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6923 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10860 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14228 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6653 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18787 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17685 | 82 | 4% | 2% | -47% | -86% | -86% |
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
| 12/7 9:59:57 AM | USDJPY | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:59:57 AM | WTI | DOWN | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:59:57 AM | BTC | UP | 2 sec | -0.070% | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:59:57 AM | COPPER | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:59:57 AM | PLATINUM | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:59:37 AM | SILVER | UP | 23 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:59:21 AM | 10YRRATE | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:59:05 AM | BNB | UP | 55 sec | -0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | DOGE | UP | 69 sec | -0.304% | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:58:50 AM | NATGAS | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | NEAR | UP | 69 sec | -0.564% | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:58:50 AM | USDMXN | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | 5YRRATE | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | 2YRRATE | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | 30YRRATE | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | GOLD | UP | 69 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:50 AM | ZEC | UP | 69 sec | -0.502% | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:58:02 AM | SOL | UP | 2.0 min | -0.506% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:02 AM | XRP | UP | 2.0 min | -0.481% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 9:58:02 AM | ETH | UP | 2.0 min | -0.360% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 9:57:46 AM | HYPE | UP | 2.2 min | -0.643% | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:57:46 AM | USDCAD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:57:11 AM | GBPUSD | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:56:23 AM | AUDUSD | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:55:16 AM | INX | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:44:58 AM | EURUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:44:58 AM | INX | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:44:58 AM | AUDUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 9:44:42 AM | BNB | DOWN | 18 sec | +0.016% | 0¢ | ❌ Lost | $0.00 |
| 12/7 9:44:22 AM | HYPE | DOWN | 37 sec | +0.226% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
