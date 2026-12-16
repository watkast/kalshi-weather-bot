# 15-Minute 1¢ Study

*Updated Wed Dec 16, 10:39 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5720 finished bets | 1% | $181.05 | +29% | +3.17¢ | $68.90 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5451 | $82.60 | +14% |
| Volatility model ≥ 2%, hold to the close | 10758 | -$70.25 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5720 | -$78.20 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80730 | 80649 | 289 (0%) | 1.07% | -$5,689.30 (-58%) | Hold to the close: -$5,689.30 (-58%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 47361 | 4.5% | 0.4% (183) | -667% | ❌ Worse |
| Momentum model | 47361 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47361 | 7.9% | 0.4% (183) | -815% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47361 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10758 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5720 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3303 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8958 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5451 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3548 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19469 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13557 | 100 | -18% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8942 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47573 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19149 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13927 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80649 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,689.30 | -58% | — |
| Sell at 2¢ | 3385 | 4% | -$8,519.20 | -88% | 47 sec |
| Sell at 3¢ | 2265 | 3% | -$8,515.95 | -87% | 49 sec |
| Sell at 5¢ | 1525 | 2% | -$8,380.05 | -86% | 63 sec |
| Sell at 10¢ | 915 | 1% | -$8,088.65 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,476.78 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,809.05 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4436 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26331 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19845 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30024 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5317 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5312 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5301 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5296 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5292 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5289 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5258 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5255 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5253 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2790 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2785 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2735 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2487 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2434 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2396 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2345 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2326 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2314 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2254 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1930 | 9 | 2% | 1% | -56% | -91% | -90% |
| USDCAD | 1817 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1439 | 2 | 2% | 1% | -87% | -97% | -96% |
| 10YRRATE | 655 | 2 | 3% | 1% | -72% | -80% | -79% |
| 30YRRATE | 650 | 1 | 3% | 1% | -86% | -95% | -94% |
| 5YRRATE | 630 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 597 | 4 | 3% | 2% | -37% | -63% | -62% |
| USDMXN | 263 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 229 | 1 | 3% | 1% | -59% | -94% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40938 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39711 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6548 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7271 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11468 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15264 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7007 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18498 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,287 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 10:39:46 AM | 30YRRATE | DOWN | 5.2 min | — | — | In play | — |
| 12/16 10:29:26 AM | ZEC | UP | 33 sec | -0.214% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:29:26 AM | GOLD | UP | 33 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:29:26 AM | XRP | DOWN | 33 sec | +0.111% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:29:26 AM | 2YRRATE | DOWN | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:29:10 AM | 30YRRATE | DOWN | 49 sec | — | 5¢ | ❌ Lost | -$0.15 |
| 12/16 10:29:10 AM | 5YRRATE | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:28:54 AM | PLATINUM | UP | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:28:38 AM | NEAR | UP | 82 sec | -0.406% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:28:38 AM | SOL | UP | 82 sec | -0.297% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:28:38 AM | HYPE | DOWN | 82 sec | +0.313% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:28:01 AM | 10YRRATE | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:28:01 AM | INX | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:27:45 AM | COPPER | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:27:31 AM | DOGE | UP | 2.5 min | -0.380% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:27:13 AM | USDMXN | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:25:31 AM | EURUSD | UP | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:25:31 AM | USDCAD | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:24:58 AM | GBPUSD | UP | 5.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:23:50 AM | AUDUSD | UP | 6.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:22:45 AM | USDJPY | DOWN | 7.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:14:52 AM | USDJPY | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:14:52 AM | DOGE | DOWN | 7 sec | -0.009% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:14:52 AM | GOLD | DOWN | 7 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:14:52 AM | SOL | UP | 7 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:14:52 AM | SILVER | DOWN | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:14:52 AM | 30YRRATE | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:14:17 AM | ZEC | DOWN | 43 sec | +0.234% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:14:17 AM | NATGAS | DOWN | 43 sec | — | 4¢ | ❌ Lost | -$0.15 |
| 12/16 10:14:17 AM | XRP | UP | 43 sec | -0.152% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
