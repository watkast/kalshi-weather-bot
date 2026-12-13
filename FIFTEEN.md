# 15-Minute 1¢ Study

*Updated Sun Dec 13, 10:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5643 finished bets | 1% | $188.55 | +31% | +3.34¢ | $73.10 / $115.45 |

*Expect about **74 buys a day** (~$11.07/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5369 | $90.85 | +16% |
| Volatility model ≥ 2%, hold to the close | 10608 | -$53.00 | -4% |
| Volatility model ≥ 5%, sell at 50¢ | 5643 | -$70.70 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79128 | 79058 | 284 (0%) | 1.07% | -$5,567.00 (-58%) | Hold to the close: -$5,567.00 (-58%) |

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
| Volatility model | 46587 | 4.5% | 0.4% (181) | -665% | ❌ Worse |
| Momentum model | 46587 | 4.4% | 0.4% (181) | -688% | ❌ Worse |
| Mean-reversion model | 46587 | 7.9% | 0.4% (181) | -812% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46587 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10608 | 86 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5643 | 57 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3258 | 35 | +62% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8820 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5369 | 47 | +16% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3495 | 31 | +30% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19141 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13325 | 100 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8794 | 73 | -5% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46799 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18717 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79058 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,567.00 | -58% | — |
| Sell at 2¢ | 3301 | 4% | -$8,348.74 | -87% | 47 sec |
| Sell at 3¢ | 2206 | 3% | -$8,346.66 | -87% | 49 sec |
| Sell at 5¢ | 1484 | 2% | -$8,214.40 | -86% | 63 sec |
| Sell at 10¢ | 892 | 1% | -$7,926.48 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,330.82 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,664.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4292 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25813 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19501 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29439 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5233 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5224 | 17 | 5% | 2% | -57% | -89% | -87% |
| SOL | 5214 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5210 | 15 | 5% | 2% | -63% | -86% | -86% |
| BNB | 5206 | 23 | 5% | 2% | -43% | -86% | -86% |
| ETH | 5203 | 21 | 7% | 3% | -49% | -82% | -82% |
| XRP | 5171 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5169 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5169 | 25 | 5% | 2% | -33% | -86% | -88% |
| WTI | 2738 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2726 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2676 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2432 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2384 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2339 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2290 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2280 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2265 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2203 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1876 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1763 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1387 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 637 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 630 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 608 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |
| USDMXN | 221 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40119 | 150 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 38939 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6469 | 25 | 2% | 1% | -27% | -80% | -80% |
| 0.05–0.1% | 7173 | 29 | 3% | 1% | -33% | -89% | -89% |
| 0.1–0.2% | 11299 | 39 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14946 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6897 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19650 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18245 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19353 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21810 | 57 | 4% | 2% | -70% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,295 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/13 10:44:47 AM | DOGE | UP | 12 sec | -0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/13 10:44:31 AM | HYPE | DOWN | 28 sec | +0.051% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:44:15 AM | NEAR | UP | 44 sec | -0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/13 10:43:43 AM | BNB | DOWN | 76 sec | +0.022% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:43:27 AM | ZEC | DOWN | 1.5 min | +0.215% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:43:11 AM | ETH | DOWN | 1.8 min | +0.132% | 0¢ | ❌ Lost | -$0.15 |
| 12/13 10:43:11 AM | BTC | DOWN | 1.8 min | +0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:42:13 AM | SOL | UP | 2.8 min | -0.228% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:41:57 AM | XRP | UP | 3.0 min | -0.178% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:27:45 AM | ZEC | DOWN | 2.2 min | +0.298% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:26:26 AM | HYPE | DOWN | 3.5 min | +0.257% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:26:26 AM | NEAR | DOWN | 3.5 min | +0.380% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:25:38 AM | BNB | DOWN | 4.3 min | +0.272% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:25:22 AM | DOGE | DOWN | 4.6 min | +0.259% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:25:06 AM | ETH | DOWN | 4.9 min | +0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:25:06 AM | BTC | DOWN | 4.9 min | +0.318% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:24:50 AM | XRP | DOWN | 5.2 min | +0.268% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:24:35 AM | SOL | DOWN | 5.4 min | +0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:14:53 AM | BNB | UP | 7 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/13 10:14:37 AM | SOL | DOWN | 23 sec | +0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:14:37 AM | ZEC | UP | 23 sec | -0.100% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:14:21 AM | NEAR | UP | 39 sec | -0.204% | 0¢ | ❌ Lost | -$0.15 |
| 12/13 10:14:05 AM | DOGE | UP | 55 sec | -0.148% | 0¢ | ❌ Lost | -$0.15 |
| 12/13 10:13:17 AM | ETH | DOWN | 1.7 min | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:11:58 AM | HYPE | DOWN | 3.0 min | +0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 10:11:42 AM | XRP | DOWN | 3.3 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 9:59:51 AM | HYPE | DOWN | 9 sec | +0.029% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 9:59:35 AM | ZEC | UP | 25 sec | -0.097% | 0¢ | ❌ Lost | $0.00 |
| 12/13 9:59:18 AM | BNB | DOWN | 41 sec | -0.018% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 9:59:18 AM | NEAR | DOWN | 41 sec | -0.012% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
