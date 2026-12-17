# 15-Minute 1¢ Study

*Updated Thu Dec 17, 8:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5762 finished bets | 1% | $176.40 | +28% | +3.06¢ | $94.80 / $81.60 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5499 | $77.35 | +13% |
| Volatility model ≥ 2%, hold to the close | 10850 | -$81.05 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5762 | -$82.85 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81895 | 81815 | 295 (0%) | 1.07% | -$5,751.40 (-58%) | Hold to the close: -$5,751.40 (-58%) |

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
| Volatility model | 47861 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47861 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47861 | 7.9% | 0.4% (189) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47861 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10850 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5762 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3326 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9040 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5499 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3579 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19671 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13696 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9033 | 73 | -8% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48073 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19484 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14258 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81815 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,751.40 | -58% | — |
| Sell at 2¢ | 3439 | 4% | -$8,651.26 | -88% | 47 sec |
| Sell at 3¢ | 2301 | 3% | -$8,648.01 | -88% | 49 sec |
| Sell at 5¢ | 1544 | 2% | -$8,513.80 | -86% | 63 sec |
| Sell at 10¢ | 928 | 1% | -$8,217.72 | -83% | 66 sec |
| Sell at 25¢ | 499 | 1% | -$7,599.71 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,907.90 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4534 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26727 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20098 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30443 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5374 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5369 | 19 | 5% | 2% | -53% | -89% | -87% |
| SOL | 5358 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5354 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5347 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5342 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5315 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5307 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5307 | 26 | 5% | 2% | -32% | -86% | -88% |
| GOLD | 2832 | 9 | 6% | 2% | -61% | -82% | -84% |
| WTI | 2830 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2783 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2528 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2467 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2443 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2390 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2364 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2356 | 11 | 3% | 1% | -56% | -80% | -79% |
| PALLADIUM | 2291 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1977 | 9 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 1857 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1474 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 676 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 672 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 650 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 612 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 301 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 239 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41442 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40373 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6585 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7321 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11589 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15483 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7080 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18819 | 84 | 5% | 2% | -49% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,259 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 7:59:53 AM | 2YRRATE | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:59:19 AM | USDMXN | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:58:47 AM | SILVER | UP | 73 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:58:47 AM | GOLD | UP | 73 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:58:27 AM | 30YRRATE | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:58:11 AM | WTI | UP | 1.8 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:57:55 AM | PALLADIUM | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:57:55 AM | BRENT | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:55:55 AM | INX | DOWN | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:55:39 AM | ZEC | DOWN | 4.3 min | +1.661% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:55:39 AM | COPPER | DOWN | 4.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | ETH | DOWN | 5.7 min | +1.530% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | NEAR | DOWN | 5.7 min | +0.985% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | BTC | DOWN | 5.7 min | +1.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | BNB | DOWN | 5.7 min | +1.080% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | DOGE | DOWN | 5.7 min | +1.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | XRP | DOWN | 5.7 min | +0.976% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:54:16 AM | SOL | DOWN | 5.7 min | +1.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:53:34 AM | HYPE | DOWN | 6.4 min | +1.022% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:52 AM | AUDUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:52 AM | WTI | DOWN | 8 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:44:36 AM | USDJPY | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:36 AM | NEAR | UP | 23 sec | -0.074% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:36 AM | EURUSD | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:20 AM | BTC | DOWN | 39 sec | +0.138% | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:44:20 AM | USDMXN | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:04 AM | ETH | DOWN | 55 sec | +0.253% | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:44:04 AM | ZEC | DOWN | 55 sec | +0.119% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:44:04 AM | GBPUSD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:43:33 AM | USDCAD | DOWN | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
