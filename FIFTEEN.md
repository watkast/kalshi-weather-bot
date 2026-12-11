# 15-Minute 1¢ Study

*Updated Fri Dec 11, 11:49 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5568 finished bets | 1% | $197.10 | +33% | +3.54¢ | $77.00 / $120.10 |

*Expect about **75 buys a day** (~$11.21/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5305 | $97.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 10484 | -$38.90 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5568 | -$62.15 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78366 | 78296 | 283 (0%) | 1.07% | -$5,497.90 (-58%) | Hold to the close: -$5,497.90 (-58%) |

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
| Volatility model | 45977 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45977 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45977 | 7.9% | 0.4% (181) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45977 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10484 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5568 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3207 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8714 | 65 | -7% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5305 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3441 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18898 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13155 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8688 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46189 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18649 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13458 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78296 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,497.90 | -58% | — |
| Sell at 2¢ | 3268 | 4% | -$8,288.22 | -88% | 47 sec |
| Sell at 3¢ | 2189 | 3% | -$8,284.19 | -88% | 49 sec |
| Sell at 5¢ | 1470 | 2% | -$8,154.40 | -86% | 63 sec |
| Sell at 10¢ | 887 | 1% | -$7,863.93 | -83% | 65 sec |
| Sell at 25¢ | 477 | 1% | -$7,265.03 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,595.40 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4253 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25546 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19320 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29164 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5164 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5155 | 17 | 5% | 2% | -57% | -89% | -87% |
| SOL | 5148 | 21 | 5% | 2% | -47% | -87% | -86% |
| DOGE | 5143 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5138 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5134 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5103 | 25 | 5% | 2% | -32% | -86% | -88% |
| XRP | 5103 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5101 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2727 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2716 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2666 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2423 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2374 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2330 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2284 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2274 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2259 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2194 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1868 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1756 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1380 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 633 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 618 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 599 | 3 | 4% | 2% | -53% | -94% | -95% |
| 2YRRATE | 578 | 4 | 3% | 2% | -35% | -62% | -61% |
| INX | 215 | 1 | 3% | 1% | -57% | -94% | -96% |
| USDMXN | 213 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39755 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38541 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6386 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7068 | 29 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 11109 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14750 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6861 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18087 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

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
| 12/11 11:44:46 AM | BNB | UP | 14 sec | -0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/11 11:44:46 AM | BTC | UP | 14 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/11 11:44:29 AM | 5YRRATE | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:44:29 AM | 2YRRATE | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:44:13 AM | XRP | DOWN | 47 sec | +0.117% | 1¢ | ❌ Lost | $0.00 |
| 12/11 11:44:13 AM | INX | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:44:13 AM | ETH | DOWN | 47 sec | +0.083% | 0¢ | ❌ Lost | $0.00 |
| 12/11 11:43:40 AM | GBPUSD | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:43:23 AM | PLATINUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:43:23 AM | GOLD | DOWN | 1.6 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/11 11:42:35 AM | USDMXN | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:16 AM | SOL | UP | 2.7 min | -0.368% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:16 AM | COPPER | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:16 AM | PALLADIUM | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:16 AM | AUDUSD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:00 AM | SILVER | DOWN | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:00 AM | NEAR | UP | 3.0 min | -0.598% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 11:42:00 AM | EURUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:41:10 AM | ZEC | UP | 3.8 min | -0.726% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:40:54 AM | HYPE | UP | 4.1 min | -0.536% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 11:39:48 AM | NATGAS | UP | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:29:48 AM | 30YRRATE | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:29:48 AM | PLATINUM | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:29:48 AM | USDJPY | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:29:48 AM | PALLADIUM | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:29:29 AM | SOL | DOWN | 31 sec | +0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/11 11:29:13 AM | BNB | DOWN | 47 sec | +0.052% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:29:13 AM | 5YRRATE | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:28:57 AM | INX | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:28:57 AM | BTC | UP | 63 sec | -0.088% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
