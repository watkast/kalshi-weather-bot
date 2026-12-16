# 15-Minute 1¢ Study

*Updated Tue Dec 15, 11:08 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5712 finished bets | 1% | $181.65 | +29% | +3.18¢ | $69.35 / $112.30 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5440 | $83.50 | +15% |
| Volatility model ≥ 2%, hold to the close | 10741 | -$68.45 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5712 | -$77.60 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80400 | 80320 | 288 (0%) | 1.07% | -$5,664.45 (-58%) | Hold to the close: -$5,664.45 (-58%) |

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
| Volatility model | 47223 | 4.5% | 0.4% (182) | -668% | ❌ Worse |
| Momentum model | 47223 | 4.4% | 0.4% (182) | -692% | ❌ Worse |
| Mean-reversion model | 47223 | 7.9% | 0.4% (182) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47223 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10741 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5712 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3296 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8940 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5440 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3542 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19418 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13531 | 100 | -18% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8928 | 73 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47435 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19056 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13829 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80320 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 288 | 0% | -$5,664.45 | -58% | — |
| Sell at 2¢ | 3367 | 4% | -$8,485.03 | -88% | 47 sec |
| Sell at 3¢ | 2251 | 3% | -$8,482.56 | -87% | 49 sec |
| Sell at 5¢ | 1517 | 2% | -$8,346.40 | -86% | 63 sec |
| Sell at 10¢ | 909 | 1% | -$8,057.66 | -83% | 66 sec |
| Sell at 25¢ | 488 | 1% | -$7,451.17 | -77% | 80 sec |
| Sell at 50¢ | 306 | 0% | -$6,776.95 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4401 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26232 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19782 | 67 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29892 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5302 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5296 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5286 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5280 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5277 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5274 | 23 | 5% | 2% | -44% | -86% | -86% |
| XRP | 5242 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5240 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5238 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2779 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2770 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2722 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2476 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2422 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2386 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2334 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2314 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2302 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2245 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1920 | 9 | 2% | 1% | -56% | -91% | -90% |
| USDCAD | 1808 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1428 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 649 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 643 | 1 | 2% | 1% | -85% | -96% | -94% |
| 5YRRATE | 623 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 590 | 4 | 3% | 2% | -37% | -62% | -62% |
| USDMXN | 252 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40768 | 153 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39552 | 135 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6541 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7262 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11440 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15203 | 62 | 7% | 3% | -53% | -86% | -85% |
| Over 0.5% | 6974 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20306 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22290 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,297 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 10:59:32 PM | PLATINUM | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:59:32 PM | ZEC | UP | 28 sec | -0.103% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:58:55 PM | NATGAS | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:58:55 PM | USDCAD | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:58:39 PM | GBPUSD | UP | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:57:26 PM | HYPE | UP | 2.5 min | -0.384% | 6¢ | ❌ Lost | -$0.15 |
| 12/15 10:57:26 PM | COPPER | UP | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:54 PM | AUDUSD | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:54 PM | USDJPY | UP | 3.1 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:38 PM | ETH | UP | 3.4 min | -0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:38 PM | BNB | UP | 3.4 min | -0.278% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:38 PM | BTC | UP | 3.4 min | -0.369% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:18 PM | SOL | UP | 3.7 min | -0.317% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:56:02 PM | NEAR | UP | 4.0 min | -0.590% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:53:16 PM | DOGE | UP | 6.7 min | -0.480% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:52:25 PM | XRP | UP | 7.6 min | -0.564% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:44:26 PM | ETH | DOWN | 33 sec | +0.082% | 0¢ | ❌ Lost | $0.00 |
| 12/15 10:44:26 PM | SOL | UP | 33 sec | -0.043% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:44:26 PM | GOLD | UP | 33 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:44:10 PM | XRP | UP | 49 sec | -0.121% | 0¢ | ❌ Lost | $0.00 |
| 12/15 10:43:54 PM | WTI | UP | 66 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:43:54 PM | BTC | UP | 66 sec | -0.075% | 1¢ | ❌ Lost | $0.00 |
| 12/15 10:43:54 PM | BRENT | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:43:54 PM | USDCAD | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:43:35 PM | BNB | UP | 84 sec | -0.230% | 0¢ | ❌ Lost | $0.00 |
| 12/15 10:43:35 PM | DOGE | UP | 84 sec | -0.212% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:43:35 PM | USDMXN | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:43:03 PM | USDJPY | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 10:42:47 PM | HYPE | UP | 2.2 min | -0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 10:42:28 PM | ZEC | UP | 2.5 min | -0.491% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
