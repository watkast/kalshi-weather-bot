# 15-Minute 1¢ Study

*Updated Mon Dec 21, 1:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6121 finished bets | 1% | $192.95 | +29% | +3.15¢ | $90.50 / $102.45 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5828 | $111.65 | +18% |
| Volatility model ≥ 2%, hold to the close | 11502 | -$31.70 | -2% |
| Momentum model ≥ 2%, hold to the close | 9561 | -$56.80 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86144 | 86063 | 324 (0%) | 1.07% | -$5,836.80 (-56%) | Hold to the close: -$5,836.80 (-56%) |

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
| Volatility model | 50475 | 4.5% | 0.4% (207) | -644% | ❌ Worse |
| Momentum model | 50475 | 4.4% | 0.4% (207) | -668% | ❌ Worse |
| Mean-reversion model | 50475 | 7.9% | 0.4% (207) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50475 | 207 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11502 | 95 | -2% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6121 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3552 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9561 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5828 | 52 | +18% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3794 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20815 | 134 | -29% | -81% | -82% | -79% |
| Mean-reversion model ≥ 5% | 14502 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9581 | 80 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50732 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20314 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15017 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86063 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 324 | 0% | -$5,836.80 | -56% | — |
| Sell at 2¢ | 3638 | 4% | -$9,048.92 | -87% | 47 sec |
| Sell at 3¢ | 2433 | 3% | -$9,045.93 | -87% | 49 sec |
| Sell at 5¢ | 1631 | 2% | -$8,906.65 | -86% | 63 sec |
| Sell at 10¢ | 978 | 1% | -$8,587.62 | -83% | 65 sec |
| Sell at 25¢ | 532 | 1% | -$7,925.88 | -76% | 80 sec |
| Sell at 50¢ | 338 | 0% | -$7,139.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4881 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 28122 | 145 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20978 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32068 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5669 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5665 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5651 | 25 | 7% | 3% | -44% | -82% | -82% |
| DOGE | 5647 | 18 | 5% | 2% | -58% | -86% | -86% |
| SOL | 5647 | 22 | 5% | 2% | -49% | -87% | -87% |
| BNB | 5642 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5613 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5602 | 28 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5596 | 22 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2953 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2942 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2883 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2622 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2574 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2542 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2483 | 7 | 2% | 1% | -74% | -81% | -81% |
| USDJPY | 2471 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2460 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2388 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2078 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1962 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1583 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 709 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 708 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 684 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 378 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43555 | 177 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42508 | 147 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6867 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7684 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12243 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16421 | 77 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7457 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21429 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,407 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 12:59:57 AM | WTI | UP | 3 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:59:57 AM | BNB | DOWN | 3 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:59:42 AM | XRP | UP | 17 sec | -0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:59:42 AM | PALLADIUM | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:59:22 AM | BTC | UP | 38 sec | -0.047% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:59:22 AM | DOGE | UP | 38 sec | -0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:59:06 AM | GOLD | UP | 54 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:59:06 AM | NEAR | DOWN | 54 sec | +0.096% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:59:06 AM | PLATINUM | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:50 AM | 5YRRATE | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:34 AM | AUDUSD | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:34 AM | HYPE | DOWN | 86 sec | +0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:58:16 AM | ETH | DOWN | 1.7 min | +0.099% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:00 AM | ZEC | DOWN | 2.0 min | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:00 AM | EURUSD | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:00 AM | 30YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:58:00 AM | SILVER | UP | 2.0 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:58:00 AM | COPPER | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:57:44 AM | 10YRRATE | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:57:07 AM | GBPUSD | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:56:51 AM | USDJPY | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:56:20 AM | USDMXN | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:56:20 AM | SOL | DOWN | 3.6 min | +0.239% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:50 AM | BRENT | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:50 AM | EURUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:50 AM | WTI | UP | 10 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:44:34 AM | ZEC | DOWN | 26 sec | +0.126% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:34 AM | AUDUSD | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:34 AM | XRP | UP | 26 sec | -0.039% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:18 AM | BTC | UP | 42 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
