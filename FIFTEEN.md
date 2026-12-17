# 15-Minute 1¢ Study

*Updated Thu Dec 17, 8:35 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5763 finished bets | 1% | $176.25 | +28% | +3.06¢ | $94.80 / $81.45 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5499 | $77.35 | +13% |
| Volatility model ≥ 2%, hold to the close | 10851 | -$81.20 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5763 | -$83.00 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81938 | 81858 | 295 (0%) | 1.07% | -$5,757.10 (-58%) | Hold to the close: -$5,757.10 (-58%) |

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
| Volatility model | 47879 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47879 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47879 | 7.9% | 0.4% (189) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47879 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10851 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5763 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3326 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9041 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5499 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3579 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19683 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13708 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9040 | 73 | -8% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48091 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19495 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14272 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81858 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,757.10 | -58% | — |
| Sell at 2¢ | 3443 | 4% | -$8,655.92 | -88% | 47 sec |
| Sell at 3¢ | 2304 | 3% | -$8,652.54 | -88% | 49 sec |
| Sell at 5¢ | 1545 | 2% | -$8,518.85 | -86% | 63 sec |
| Sell at 10¢ | 929 | 1% | -$8,222.11 | -83% | 66 sec |
| Sell at 25¢ | 500 | 1% | -$7,602.10 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,913.60 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4544 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26737 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20109 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30455 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5376 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5371 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5360 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5356 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5349 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5344 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5317 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5309 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5309 | 26 | 5% | 2% | -32% | -86% | -88% |
| GOLD | 2834 | 9 | 6% | 2% | -61% | -82% | -84% |
| WTI | 2832 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2784 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2529 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2469 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2445 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2390 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2364 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2357 | 11 | 3% | 1% | -56% | -80% | -79% |
| PALLADIUM | 2293 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1979 | 9 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 1858 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1476 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 677 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 673 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 651 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 613 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 302 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 241 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41473 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40385 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6585 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7321 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11589 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15490 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7091 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18862 | 84 | 5% | 2% | -49% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,258 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 8:29:51 AM | GOLD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:29:51 AM | USDMXN | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:29:51 AM | EURUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:29:19 AM | WTI | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:29:00 AM | PALLADIUM | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:29:00 AM | BRENT | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:28:12 AM | NATGAS | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:28:12 AM | INX | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:26:12 AM | 2YRRATE | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:25:56 AM | 30YRRATE | UP | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:25:56 AM | 5YRRATE | UP | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:25:56 AM | 10YRRATE | UP | 4.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:25:17 AM | HYPE | UP | 4.7 min | -0.814% | 2¢ | ❌ Lost | -$0.15 |
| 12/17 8:25:01 AM | AUDUSD | UP | 5.0 min | — | 38¢ | ❌ Lost | -$0.15 |
| 12/17 8:24:29 AM | GBPUSD | UP | 5.5 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/17 8:24:29 AM | BNB | UP | 5.5 min | -0.768% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:24:08 AM | SOL | UP | 5.9 min | -0.931% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:24:08 AM | NEAR | UP | 5.9 min | -0.926% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:24:08 AM | DOGE | UP | 5.9 min | -1.072% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:23:52 AM | BTC | UP | 6.1 min | -1.042% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:23:52 AM | XRP | UP | 6.1 min | -1.031% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:23:36 AM | ETH | UP | 6.4 min | -1.217% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:23:21 AM | SILVER | UP | 6.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:22:46 AM | ZEC | UP | 7.2 min | -1.352% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:14:30 AM | PLATINUM | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:14:14 AM | WTI | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:14:14 AM | ZEC | UP | 46 sec | -0.206% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:14:14 AM | DOGE | DOWN | 46 sec | +0.344% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:14:14 AM | XRP | DOWN | 46 sec | +0.453% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:14:14 AM | BRENT | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
