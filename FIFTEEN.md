# 15-Minute 1¢ Study

*Updated Thu Dec 17, 7:22 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| Volatility model ≥ 2%, hold to the close | 10849 | -$80.90 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5762 | -$82.85 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81831 | 81751 | 295 (0%) | 1.07% | -$5,743.00 (-58%) | Hold to the close: -$5,743.00 (-58%) |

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
| Volatility model | 47835 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47835 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47835 | 7.9% | 0.4% (189) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47835 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10849 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5762 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3326 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9040 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5499 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3579 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19660 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13687 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9028 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48047 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19467 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14237 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81751 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,743.00 | -58% | — |
| Sell at 2¢ | 3439 | 4% | -$8,642.86 | -88% | 47 sec |
| Sell at 3¢ | 2301 | 3% | -$8,639.61 | -88% | 49 sec |
| Sell at 5¢ | 1544 | 2% | -$8,505.40 | -86% | 63 sec |
| Sell at 10¢ | 928 | 1% | -$8,209.32 | -83% | 66 sec |
| Sell at 25¢ | 499 | 1% | -$7,591.31 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,899.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4521 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26708 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20084 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30425 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5371 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5366 | 19 | 5% | 2% | -53% | -89% | -87% |
| SOL | 5355 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5351 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5344 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5340 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5312 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5304 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5304 | 26 | 5% | 2% | -32% | -86% | -88% |
| GOLD | 2830 | 9 | 6% | 2% | -61% | -82% | -84% |
| WTI | 2828 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2780 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2527 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2465 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2441 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2387 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2363 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2354 | 11 | 3% | 1% | -56% | -80% | -79% |
| PALLADIUM | 2289 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1975 | 9 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 1856 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1472 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 674 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 669 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 648 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 610 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 298 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41417 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40334 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6585 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7320 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11583 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15475 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7069 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18755 | 84 | 5% | 2% | -49% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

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
| 12/17 7:14:59 AM | 5YRRATE | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:14:59 AM | 2YRRATE | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:14:43 AM | USDCAD | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:14:43 AM | ETH | DOWN | 17 sec | +0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:14:43 AM | 10YRRATE | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:14:43 AM | NEAR | DOWN | 17 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:14:27 AM | 30YRRATE | DOWN | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:14:27 AM | NATGAS | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:13:19 AM | ZEC | UP | 1.7 min | -0.330% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:13:19 AM | BNB | UP | 1.7 min | -0.233% | 0¢ | ❌ Lost | $0.00 |
| 12/17 7:12:44 AM | COPPER | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:12:28 AM | DOGE | UP | 2.5 min | -0.255% | 2¢ | ❌ Lost | $0.00 |
| 12/17 7:12:11 AM | SOL | UP | 2.8 min | -0.293% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:11:07 AM | GBPUSD | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:11:07 AM | EURUSD | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:51 AM | SILVER | UP | 4.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:35 AM | AUDUSD | UP | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:16 AM | USDMXN | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:16 AM | XRP | UP | 4.7 min | -0.433% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:00 AM | USDJPY | DOWN | 5.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:00 AM | GOLD | UP | 5.0 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/17 7:10:00 AM | BTC | UP | 5.0 min | -0.422% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:09:44 AM | PLATINUM | UP | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:09:08 AM | PALLADIUM | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:09:08 AM | BRENT | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 7:08:52 AM | WTI | DOWN | 6.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 7:08:52 AM | HYPE | UP | 6.1 min | -0.626% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 6:59:40 AM | 30YRRATE | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:59:40 AM | USDCAD | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:59:40 AM | AUDUSD | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
