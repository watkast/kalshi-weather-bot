# 15-Minute 1¢ Study

*Updated Fri Dec 11, 2:06 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5578 finished bets | 1% | $196.20 | +33% | +3.52¢ | $76.25 / $119.95 |

*Expect about **75 buys a day** (~$11.22/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5314 | $96.70 | +17% |
| Volatility model ≥ 2%, hold to the close | 10499 | -$40.25 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5578 | -$63.05 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78554 | 78484 | 283 (0%) | 1.07% | -$5,521.00 (-58%) | Hold to the close: -$5,521.00 (-58%) |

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
| Volatility model | 46053 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 46053 | 4.4% | 0.4% (181) | -680% | ❌ Worse |
| Mean-reversion model | 46053 | 7.9% | 0.4% (181) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46053 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10499 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5578 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3214 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8728 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5314 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3447 | 31 | +31% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18933 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13179 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8701 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46265 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18695 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13524 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78484 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,521.00 | -58% | — |
| Sell at 2¢ | 3278 | 4% | -$8,308.72 | -88% | 47 sec |
| Sell at 3¢ | 2194 | 3% | -$8,305.34 | -88% | 49 sec |
| Sell at 5¢ | 1474 | 2% | -$8,174.90 | -86% | 63 sec |
| Sell at 10¢ | 889 | 1% | -$7,884.41 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,284.82 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,618.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4267 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25612 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19363 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29229 | 71 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5172 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5163 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5157 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5151 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5146 | 23 | 5% | 2% | -42% | -86% | -86% |
| ETH | 5142 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5112 | 25 | 5% | 2% | -33% | -86% | -88% |
| XRP | 5112 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5110 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2735 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2722 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2672 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2428 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2381 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2335 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2288 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2280 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2264 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2200 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1873 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1761 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1386 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 637 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 627 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 608 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |
| USDMXN | 218 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39864 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38620 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6398 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7074 | 29 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 11129 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14778 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6871 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18107 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19226 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,218 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/11 1:59:48 PM | 5YRRATE | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:48 PM | XRP | UP | 12 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:59:48 PM | BNB | DOWN | 12 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:59:48 PM | AUDUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:30 PM | 30YRRATE | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:30 PM | WTI | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:59:30 PM | HYPE | UP | 29 sec | -0.134% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:14 PM | EURUSD | UP | 45 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:58:58 PM | SOL | DOWN | 61 sec | +0.247% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:58:58 PM | NEAR | UP | 61 sec | -0.295% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:58:42 PM | BTC | UP | 78 sec | -0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:58:42 PM | USDMXN | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:58:23 PM | PLATINUM | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:58:07 PM | DOGE | DOWN | 1.9 min | +0.222% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:57:51 PM | ETH | UP | 2.1 min | -0.108% | 6¢ | ❌ Lost | -$0.15 |
| 12/11 1:57:51 PM | INX | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:55:05 PM | GBPUSD | UP | 4.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/11 1:44:47 PM | NATGAS | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:44:31 PM | SOL | DOWN | 29 sec | +0.020% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:44:13 PM | USDJPY | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:43:41 PM | EURUSD | UP | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:35 PM | BTC | DOWN | 2.4 min | +0.178% | 2¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:18 PM | USDMXN | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:18 PM | ETH | DOWN | 2.7 min | +0.209% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:18 PM | BNB | DOWN | 2.7 min | +0.190% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:42:18 PM | DOGE | DOWN | 2.7 min | +0.205% | 2¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:18 PM | 10YRRATE | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:01 PM | ZEC | DOWN | 3.0 min | +0.532% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:42:01 PM | PALLADIUM | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:41:45 PM | SILVER | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
