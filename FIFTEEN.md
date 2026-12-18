# 15-Minute 1¢ Study

*Updated Fri Dec 18, 2:02 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5866 finished bets | 1% | $221.30 | +35% | +3.77¢ | $89.25 / $132.05 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5592 | $137.75 | +23% |
| Volatility model ≥ 2%, hold to the close | 11058 | $6.65 | +1% |
| Momentum model ≥ 2%, hold to the close | 9210 | -$16.45 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84035 | 83955 | 315 (0%) | 1.07% | -$5,730.00 (-57%) | Hold to the close: -$5,730.00 (-57%) |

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
| Volatility model | 48829 | 4.5% | 0.4% (201) | -635% | ❌ Worse |
| Momentum model | 48829 | 4.4% | 0.4% (201) | -657% | ❌ Worse |
| Mean-reversion model | 48829 | 7.9% | 0.4% (201) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48829 | 201 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11058 | 94 | +1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5866 | 61 | +35% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3386 | 38 | +69% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9210 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5592 | 52 | +23% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3645 | 34 | +36% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20081 | 132 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13985 | 108 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9223 | 79 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49041 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20059 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14855 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83955 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 315 | 0% | -$5,730.00 | -57% | — |
| Sell at 2¢ | 3547 | 4% | -$8,867.78 | -87% | 47 sec |
| Sell at 3¢ | 2378 | 3% | -$8,862.58 | -87% | 49 sec |
| Sell at 5¢ | 1597 | 2% | -$8,723.95 | -86% | 63 sec |
| Sell at 10¢ | 958 | 1% | -$8,409.02 | -83% | 65 sec |
| Sell at 25¢ | 521 | 1% | -$7,757.49 | -77% | 80 sec |
| Sell at 50¢ | 330 | 0% | -$7,002.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4721 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27425 | 141 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20512 | 72 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 31284 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5482 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5476 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5464 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5460 | 17 | 5% | 2% | -60% | -86% | -86% |
| ETH | 5458 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5449 | 26 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5423 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5418 | 28 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5411 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2912 | 10 | 6% | 2% | -58% | -82% | -83% |
| WTI | 2910 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2855 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2593 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2546 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2520 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2452 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2442 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2432 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2359 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2051 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1933 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1546 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 706 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 705 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 680 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 635 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 362 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42527 | 171 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 41428 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6682 | 26 | 2% | 1% | -26% | -80% | -80% |
| 0.05–0.1% | 7433 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11793 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15862 | 73 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7256 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20342 | 99 | 4% | 2% | -42% | -86% | -85% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,220 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 1:59:50 PM | ZEC | DOWN | 9 sec | +0.179% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:50 PM | NEAR | DOWN | 9 sec | +0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:50 PM | BRENT | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:50 PM | WTI | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:50 PM | XRP | DOWN | 9 sec | +0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:34 PM | ETH | DOWN | 25 sec | +0.149% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:18 PM | NATGAS | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:18 PM | USDMXN | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:18 PM | BNB | DOWN | 42 sec | -0.027% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:02 PM | BTC | DOWN | 58 sec | +0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:58:14 PM | COPPER | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:58:14 PM | DOGE | DOWN | 1.8 min | +0.171% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:58:14 PM | USDCAD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:57:40 PM | USDJPY | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:57:24 PM | PLATINUM | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:56:37 PM | HYPE | DOWN | 3.4 min | +0.392% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:56:21 PM | AUDUSD | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:56:21 PM | SILVER | UP | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:56:05 PM | GOLD | UP | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:54:44 PM | GBPUSD | UP | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:53:56 PM | EURUSD | UP | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:51 PM | GOLD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:51 PM | BRENT | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:51 PM | INX | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:35 PM | DOGE | UP | 25 sec | -0.046% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:35 PM | NATGAS | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:35 PM | PALLADIUM | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:44:01 PM | SILVER | UP | 59 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:43:30 PM | 5YRRATE | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:43:30 PM | HYPE | UP | 89 sec | -0.310% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
