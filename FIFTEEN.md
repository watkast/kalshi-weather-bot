# 15-Minute 1¢ Study

*Updated Tue Dec 8, 2:03 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5447 finished bets | 1% | $208.65 | +35% | +3.83¢ | $82.85 / $125.80 |

*Expect about **77 buys a day** (~$11.50/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5195 | $93.50 | +17% |
| Volatility model ≥ 2%, hold to the close | 10251 | -$14.30 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5447 | -$50.60 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76230 | 76179 | 274 (0%) | 1.07% | -$5,369.50 (-58%) | Hold to the close: -$5,369.50 (-58%) |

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
| Volatility model | 45013 | 4.5% | 0.4% (178) | -656% | ❌ Worse |
| Momentum model | 45013 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 45013 | 7.9% | 0.4% (178) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45013 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10251 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5447 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3143 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8537 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5195 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3372 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18467 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12839 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8483 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45225 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18059 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12895 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76179 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,369.50 | -58% | — |
| Sell at 2¢ | 3160 | 4% | -$8,061.90 | -88% | 47 sec |
| Sell at 3¢ | 2112 | 3% | -$8,059.82 | -88% | 49 sec |
| Sell at 5¢ | 1418 | 2% | -$7,933.80 | -86% | 63 sec |
| Sell at 10¢ | 857 | 1% | -$7,648.83 | -83% | 65 sec |
| Sell at 25¢ | 464 | 1% | -$7,067.66 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,416.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4117 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24803 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18844 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28402 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5059 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5047 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5041 | 20 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5035 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5031 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5024 | 20 | 7% | 3% | -50% | -82% | -82% |
| BTC | 4998 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4997 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4993 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2649 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2637 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2584 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2350 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2304 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2249 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2218 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2203 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2187 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2127 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1788 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1677 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1307 | 2 | 2% | 1% | -86% | -97% | -97% |
| 10YRRATE | 613 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 584 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 562 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 561 | 4 | 4% | 2% | -33% | -61% | -60% |
| INX | 192 | 1 | 3% | 1% | -51% | -95% | -96% |
| USDMXN | 162 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38723 | 142 | 4% | 2% | -58% | -88% | -88% |
| DOWN (bought NO) | 37456 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6306 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6954 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10905 | 37 | 4% | 2% | -55% | -89% | -89% |
| 0.2–0.5% | 14334 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6711 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18941 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17848 | 82 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18405 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,260 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 1:59:47 AM | EURUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:59:27 AM | NEAR | DOWN | 32 sec | +0.061% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:59:27 AM | 2YRRATE | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:58:55 AM | 5YRRATE | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:58:55 AM | SILVER | UP | 64 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:58:18 AM | 30YRRATE | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:58:18 AM | GBPUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:58:02 AM | USDJPY | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:58:02 AM | PLATINUM | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:57:32 AM | USDMXN | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:57:32 AM | GOLD | UP | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:56:06 AM | ZEC | DOWN | 3.9 min | +0.886% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:55:50 AM | HYPE | DOWN | 4.2 min | +0.539% | 1¢ | ❌ Lost | $0.00 |
| 12/8 1:52:40 AM | XRP | DOWN | 7.3 min | +0.608% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:51:54 AM | BNB | DOWN | 8.1 min | +0.507% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:51:54 AM | SOL | DOWN | 8.1 min | +0.692% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:51:54 AM | DOGE | DOWN | 8.1 min | +0.768% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:51:54 AM | BTC | DOWN | 8.1 min | +0.887% | 2¢ | ❌ Lost | -$0.15 |
| 12/8 1:51:54 AM | ETH | DOWN | 8.1 min | +0.657% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:50 AM | COPPER | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:50 AM | 30YRRATE | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:30 AM | PALLADIUM | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:30 AM | BTC | DOWN | 30 sec | +0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/8 1:44:30 AM | PLATINUM | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:30 AM | ETH | DOWN | 30 sec | +0.068% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:14 AM | 5YRRATE | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:44:14 AM | SILVER | DOWN | 46 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 1:43:58 AM | BNB | DOWN | 62 sec | +0.082% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 1:43:26 AM | ZEC | DOWN | 1.6 min | +0.477% | 0¢ | ❌ Lost | $0.00 |
| 12/8 1:43:26 AM | SOL | DOWN | 1.6 min | +0.306% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
