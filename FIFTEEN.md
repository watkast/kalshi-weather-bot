# 15-Minute 1¢ Study

*Updated Thu Dec 10, 7:04 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5558 finished bets | 1% | $198.15 | +33% | +3.57¢ | $77.60 / $120.55 |

*Expect about **75 buys a day** (~$11.30/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5290 | $99.25 | +18% |
| Volatility model ≥ 2%, hold to the close | 10456 | -$35.45 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5558 | -$61.10 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77930 | 77860 | 283 (0%) | 1.07% | -$5,444.20 (-58%) | Hold to the close: -$5,444.20 (-58%) |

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
| Volatility model | 45777 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 45777 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45777 | 7.9% | 0.4% (181) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45777 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10456 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5558 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3202 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8686 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5290 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3431 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18831 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13115 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8666 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45989 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18518 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13353 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77860 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,444.20 | -58% | — |
| Sell at 2¢ | 3257 | 4% | -$8,237.38 | -88% | 47 sec |
| Sell at 3¢ | 2181 | 3% | -$8,233.61 | -88% | 49 sec |
| Sell at 5¢ | 1467 | 2% | -$8,102.65 | -86% | 63 sec |
| Sell at 10¢ | 886 | 1% | -$7,811.54 | -83% | 65 sec |
| Sell at 25¢ | 477 | 1% | -$7,211.33 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,541.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4236 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25385 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19218 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29008 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5141 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5133 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5125 | 21 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 5122 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5115 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5112 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5081 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5081 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5079 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2711 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2699 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2650 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2406 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2358 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2311 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2268 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2257 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2242 | 11 | 2% | 1% | -54% | -79% | -79% |
| PALLADIUM | 2177 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1849 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1737 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1365 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 633 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 616 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 597 | 3 | 4% | 2% | -53% | -94% | -95% |
| 2YRRATE | 577 | 4 | 3% | 2% | -35% | -62% | -61% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 206 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39505 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38355 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6371 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7049 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11068 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14644 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6842 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21267 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,223 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/10 6:59:45 PM | USDMXN | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:59:45 PM | SOL | DOWN | 15 sec | +0.101% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:59:45 PM | XRP | UP | 15 sec | -0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:59:45 PM | BTC | DOWN | 15 sec | +0.140% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:59:25 PM | EURUSD | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:59:09 PM | DOGE | DOWN | 50 sec | +0.099% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:58:16 PM | ETH | DOWN | 1.7 min | +0.233% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:58:00 PM | PLATINUM | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:58:00 PM | SILVER | UP | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:56:54 PM | GOLD | UP | 3.1 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/10 6:56:22 PM | NEAR | UP | 3.6 min | -0.621% | 3¢ | ❌ Lost | -$0.15 |
| 12/10 6:56:01 PM | BRENT | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:56:01 PM | WTI | UP | 4.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:55:14 PM | HYPE | UP | 4.8 min | -0.417% | 2¢ | ❌ Lost | -$0.15 |
| 12/10 6:55:14 PM | ZEC | UP | 4.8 min | -0.766% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:44:55 PM | COPPER | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:44:39 PM | NEAR | UP | 21 sec | -0.250% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:44:39 PM | BNB | UP | 21 sec | -0.079% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:44:24 PM | HYPE | DOWN | 36 sec | +0.185% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:44:24 PM | AUDUSD | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:44:24 PM | GBPUSD | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:44:24 PM | SOL | UP | 36 sec | -0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:44:24 PM | BTC | DOWN | 36 sec | +0.083% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:43:48 PM | DOGE | DOWN | 71 sec | +0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:43:48 PM | ZEC | DOWN | 71 sec | +0.423% | 0¢ | ❌ Lost | $0.00 |
| 12/10 6:43:48 PM | ETH | UP | 71 sec | -0.146% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:43:32 PM | USDJPY | DOWN | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 6:43:16 PM | GOLD | DOWN | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:43:16 PM | SILVER | DOWN | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/10 6:43:16 PM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
