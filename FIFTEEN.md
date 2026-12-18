# 15-Minute 1¢ Study

*Updated Fri Dec 18, 1:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5820 finished bets | 1% | $198.10 | +32% | +3.40¢ | $91.95 / $106.15 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5553 | $113.35 | +19% |
| Volatility model ≥ 2%, hold to the close | 10965 | -$38.40 | -3% |
| Momentum model ≥ 2%, hold to the close | 9140 | -$65.25 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83133 | 83053 | 306 (0%) | 1.07% | -$5,748.00 (-57%) | Hold to the close: -$5,748.00 (-57%) |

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
| Volatility model | 48437 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48437 | 4.4% | 0.4% (194) | -671% | ❌ Worse |
| Mean-reversion model | 48437 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48437 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10965 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5820 | 59 | +32% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3365 | 37 | +65% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9140 | 69 | -6% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5553 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3618 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19911 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13871 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9147 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48649 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19804 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14600 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83053 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 306 | 0% | -$5,748.00 | -57% | — |
| Sell at 2¢ | 3506 | 4% | -$8,770.44 | -87% | 47 sec |
| Sell at 3¢ | 2344 | 3% | -$8,767.84 | -87% | 49 sec |
| Sell at 5¢ | 1573 | 2% | -$8,631.55 | -86% | 63 sec |
| Sell at 10¢ | 944 | 1% | -$8,319.36 | -83% | 65 sec |
| Sell at 25¢ | 510 | 1% | -$7,685.90 | -77% | 80 sec |
| Sell at 50¢ | 321 | 0% | -$6,955.25 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4658 | 19 | 10% | 4% | -61% | -82% | -84% |
| 2–5 min | 27103 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20330 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 30949 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5440 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5433 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5422 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5416 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5412 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5405 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5379 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5371 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5371 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2880 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2873 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2824 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2562 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2514 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2488 | 10 | 3% | 1% | -62% | -95% | -95% |
| COPPER | 2426 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2412 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2399 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2329 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2023 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1904 | 5 | 3% | 1% | -75% | -90% | -90% |
| BRENT | 1511 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 690 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 686 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 665 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 623 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 338 | 0 | 1% | 1% | -100% | -99% | -98% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42079 | 164 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40974 | 142 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6648 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7396 | 33 | 3% | 1% | -26% | -89% | -88% |
| 0.1–0.2% | 11712 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15686 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7192 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20639 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,249 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 12:59:59 AM | 30YRRATE | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:59 AM | BNB | DOWN | 1 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:43 AM | BRENT | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:28 AM | SOL | DOWN | 32 sec | +0.008% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:28 AM | ETH | DOWN | 32 sec | +0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:28 AM | DOGE | UP | 32 sec | -0.063% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:28 AM | ZEC | DOWN | 32 sec | +0.073% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:28 AM | BTC | DOWN | 32 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:28 AM | NATGAS | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:28 AM | GOLD | DOWN | 32 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:28 AM | PLATINUM | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:28 AM | WTI | UP | 32 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:58:06 AM | NEAR | UP | 1.9 min | -0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:51 AM | 10YRRATE | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:51 AM | GBPUSD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:17 AM | USDJPY | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:17 AM | XRP | UP | 2.7 min | -0.236% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:01 AM | 5YRRATE | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:01 AM | EURUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:57:01 AM | COPPER | DOWN | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:56:45 AM | USDMXN | UP | 3.2 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/18 12:56:45 AM | 2YRRATE | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:56:24 AM | AUDUSD | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:55:17 AM | USDCAD | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:54:30 AM | HYPE | UP | 5.5 min | -0.541% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:44 AM | USDJPY | DOWN | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:44 AM | XRP | DOWN | 16 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:44:28 AM | ETH | UP | 32 sec | -0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:44:28 AM | NEAR | DOWN | 32 sec | +0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:44:28 AM | BNB | UP | 32 sec | -0.053% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
