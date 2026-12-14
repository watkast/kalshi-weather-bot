# 15-Minute 1¢ Study

*Updated Mon Dec 14, 1:22 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5661 finished bets | 1% | $186.90 | +31% | +3.30¢ | $71.75 / $115.15 |

*Expect about **73 buys a day** (~$11.02/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5395 | $88.45 | +16% |
| Volatility model ≥ 2%, hold to the close | 10648 | -$57.20 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5661 | -$72.35 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79401 | 79331 | 284 (0%) | 1.07% | -$5,597.75 (-58%) | Hold to the close: -$5,597.75 (-58%) |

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
| Volatility model | 46785 | 4.5% | 0.4% (181) | -666% | ❌ Worse |
| Momentum model | 46785 | 4.4% | 0.4% (181) | -690% | ❌ Worse |
| Mean-reversion model | 46785 | 7.9% | 0.4% (181) | -814% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46785 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10648 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5661 | 57 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3269 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8854 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5395 | 47 | +16% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3510 | 31 | +29% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19221 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13387 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8830 | 73 | -5% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46997 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18759 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13575 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79331 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,597.75 | -58% | — |
| Sell at 2¢ | 3316 | 4% | -$8,375.59 | -87% | 47 sec |
| Sell at 3¢ | 2216 | 3% | -$8,373.51 | -87% | 49 sec |
| Sell at 5¢ | 1492 | 2% | -$8,239.95 | -86% | 63 sec |
| Sell at 10¢ | 896 | 1% | -$7,951.99 | -83% | 66 sec |
| Sell at 25¢ | 479 | 1% | -$7,358.26 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,695.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4326 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25896 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19550 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29546 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5254 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5247 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5237 | 21 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5232 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5226 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5226 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5194 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5191 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5190 | 25 | 5% | 2% | -33% | -86% | -88% |
| WTI | 2743 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2732 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2683 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2438 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2390 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2346 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2295 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2282 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2268 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2209 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1881 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1769 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1391 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 638 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 631 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 609 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 225 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40254 | 150 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39077 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6502 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7212 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11348 | 39 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 15012 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6908 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19747 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21860 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,318 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 1:14:55 AM | 5YRRATE | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:14:55 AM | USDJPY | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:14:55 AM | NEAR | DOWN | 4 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:14:55 AM | HYPE | UP | 4 sec | -0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:14:55 AM | BTC | DOWN | 4 sec | -0.003% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:14:55 AM | AUDUSD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:14:39 AM | XRP | DOWN | 20 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:14:39 AM | SOL | UP | 20 sec | +0.001% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:14:23 AM | ZEC | DOWN | 37 sec | +0.059% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 1:14:23 AM | ETH | DOWN | 37 sec | +0.042% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 1:14:23 AM | DOGE | UP | 37 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/14 1:14:23 AM | PALLADIUM | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:14:23 AM | BNB | DOWN | 37 sec | -0.060% | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:13:48 AM | SILVER | UP | 72 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:13:32 AM | PLATINUM | UP | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:13:17 AM | EURUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 1:12:43 AM | GOLD | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 1:12:11 AM | GBPUSD | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:59:56 AM | BNB | DOWN | 4 sec | -0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:40 AM | SOL | DOWN | 20 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:25 AM | ZEC | DOWN | 34 sec | +0.189% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:25 AM | NEAR | UP | 34 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:25 AM | BRENT | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:59:25 AM | HYPE | DOWN | 34 sec | +0.097% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:25 AM | BTC | UP | 34 sec | -0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:25 AM | WTI | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:59:08 AM | 30YRRATE | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:59:08 AM | DOGE | UP | 51 sec | -0.075% | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:59:08 AM | XRP | UP | 51 sec | -0.064% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:59:08 AM | GOLD | UP | 51 sec | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
