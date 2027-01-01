# 15-Minute 1¢ Study

*Updated Fri Jan 1, 12:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6914 finished bets | 1% | $135.30 | +18% | +1.96¢ | $131.90 / $3.40 |

*Expect about **73 buys a day** (~$10.91/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6525 | $68.85 | +10% |
| Momentum model ≥ 2%, hold to the close | 10740 | -$119.40 | -10% |
| Volatility model ≥ 2%, hold to the close | 13066 | -$134.60 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98714 | 98623 | 378 (0%) | 1.07% | -$6,576.75 (-55%) | Hold to the close: -$6,576.75 (-55%) |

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
| Volatility model | 57490 | 4.4% | 0.4% (231) | -642% | ❌ Worse |
| Momentum model | 57490 | 4.3% | 0.4% (231) | -665% | ❌ Worse |
| Mean-reversion model | 57490 | 7.9% | 0.4% (231) | -789% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57490 | 231 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13066 | 101 | -9% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6914 | 63 | +18% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3998 | 39 | +46% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10740 | 78 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6525 | 54 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4233 | 35 | +21% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23761 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16611 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10970 | 85 | -12% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57749 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23314 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98623 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,576.75 | -55% | — |
| Sell at 2¢ | 4295 | 4% | -$10,234.05 | -86% | 47 sec |
| Sell at 3¢ | 2877 | 3% | -$10,200.72 | -86% | 49 sec |
| Sell at 5¢ | 1906 | 2% | -$10,027.85 | -84% | 63 sec |
| Sell at 10¢ | 1123 | 1% | -$9,613.62 | -81% | 66 sec |
| Sell at 25¢ | 604 | 1% | -$8,861.51 | -75% | 82 sec |
| Sell at 50¢ | 384 | 0% | -$7,974.75 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5893 | 25 | 11% | 4% | -60% | -81% | -82% |
| 2–5 min | 32479 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23739 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36496 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6447 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6442 | 24 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6437 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6427 | 28 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6424 | 25 | 5% | 2% | -49% | -86% | -86% |
| DOGE | 6422 | 20 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6389 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6385 | 33 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 6376 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3392 | 13 | 4% | 2% | -52% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2834 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 2002 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49860 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48763 | 170 | 4% | 2% | -60% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7670 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8688 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 14036 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18969 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8324 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24516 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 23114 | 109 | 5% | 2% | -46% | -85% | -84% |
| Afternoon (12–6pm) | 23782 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27211 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,648 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 1/1 12:44:55 AM | SOL | DOWN | 4 sec | +0.029% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:44:36 AM | ETH | UP | 23 sec | -0.015% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:44:36 AM | XRP | DOWN | 23 sec | -0.013% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:44:20 AM | HYPE | UP | 39 sec | -0.090% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:44:04 AM | ZEC | DOWN | 55 sec | +0.127% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 12:43:48 AM | BTC | DOWN | 72 sec | +0.076% | 1¢ | ❌ Lost | $0.00 |
| 1/1 12:43:48 AM | NEAR | UP | 72 sec | -0.343% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:43:09 AM | BNB | DOWN | 1.8 min | -0.006% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:43:09 AM | DOGE | UP | 1.8 min | -0.116% | 2¢ | ❌ Lost | -$0.15 |
| 1/1 12:29:59 AM | NATGAS | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 1/1 12:29:44 AM | WTI | DOWN | 15 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:29:07 AM | SOL | UP | 52 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:29:07 AM | ZEC | UP | 52 sec | -0.197% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:28:51 AM | HYPE | DOWN | 69 sec | +0.117% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:28:30 AM | BTC | UP | 1.5 min | -0.099% | 3¢ | ❌ Lost | $0.00 |
| 1/1 12:28:14 AM | XRP | UP | 1.8 min | -0.121% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:27:58 AM | DOGE | UP | 2.0 min | -0.121% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:26:37 AM | ETH | UP | 3.4 min | -0.129% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:26:03 AM | BNB | UP | 4.0 min | -0.223% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:25:10 AM | NEAR | UP | 4.8 min | -0.783% | 3¢ | ❌ Lost | -$0.15 |
| 1/1 12:14:37 AM | WTI | DOWN | 23 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:14:05 AM | BTC | UP | 55 sec | -0.075% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:14:05 AM | DOGE | UP | 55 sec | -0.112% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:14:05 AM | HYPE | UP | 55 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 1/1 12:14:05 AM | SOL | UP | 55 sec | -0.099% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 12:13:29 AM | ETH | UP | 1.5 min | -0.074% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:13:13 AM | XRP | UP | 1.8 min | -0.121% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 12:12:01 AM | BNB | UP | 3.0 min | -0.155% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 12:10:37 AM | NEAR | UP | 4.4 min | -0.684% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 11:59:48 PM | BNB | DOWN | 11 sec | -0.058% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
