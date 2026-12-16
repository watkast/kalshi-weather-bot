# 15-Minute 1¢ Study

*Updated Wed Dec 16, 8:56 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5716 finished bets | 1% | $181.20 | +29% | +3.17¢ | $69.05 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5446 | $82.90 | +14% |
| Volatility model ≥ 2%, hold to the close | 10750 | -$69.50 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5716 | -$78.05 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80569 | 80484 | 288 (0%) | 1.07% | -$5,683.80 (-59%) | Hold to the close: -$5,683.80 (-59%) |

*In play or awaiting result: 11. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 47301 | 4.5% | 0.4% (182) | -668% | ❌ Worse |
| Momentum model | 47301 | 4.4% | 0.4% (182) | -692% | ❌ Worse |
| Mean-reversion model | 47301 | 7.9% | 0.4% (182) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47301 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10750 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5716 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3299 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8950 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5446 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3544 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19447 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13544 | 100 | -18% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8935 | 73 | -6% | -77% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47513 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19108 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13863 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80484 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 288 | 0% | -$5,683.80 | -59% | — |
| Sell at 2¢ | 3377 | 4% | -$8,501.78 | -88% | 47 sec |
| Sell at 3¢ | 2257 | 3% | -$8,499.57 | -87% | 49 sec |
| Sell at 5¢ | 1520 | 2% | -$8,363.80 | -86% | 63 sec |
| Sell at 10¢ | 912 | 1% | -$8,073.08 | -83% | 66 sec |
| Sell at 25¢ | 490 | 1% | -$7,463.90 | -77% | 80 sec |
| Sell at 50¢ | 306 | 0% | -$6,796.30 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4423 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26279 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19810 | 67 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29959 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5310 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5305 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5294 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5289 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5286 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5282 | 23 | 5% | 2% | -44% | -86% | -86% |
| XRP | 5251 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5249 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5247 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2786 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2778 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2729 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2481 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2429 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2389 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2340 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2319 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2310 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2250 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1924 | 9 | 2% | 1% | -56% | -91% | -90% |
| USDCAD | 1813 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1434 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 650 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 644 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 624 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 591 | 4 | 3% | 2% | -37% | -63% | -62% |
| USDMXN | 257 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 223 | 1 | 3% | 1% | -58% | -95% | -97% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40863 | 153 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39621 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6545 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7267 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11452 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15235 | 62 | 7% | 3% | -53% | -86% | -85% |
| Over 0.5% | 6999 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18333 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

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
| 12/16 8:55:47 AM | EURUSD | UP | 4.2 min | — | — | In play | — |
| 12/16 8:55:47 AM | NEAR | UP | 4.2 min | -0.798% | — | In play | — |
| 12/16 8:55:47 AM | USDJPY | DOWN | 4.2 min | — | — | In play | — |
| 12/16 8:54:55 AM | ZEC | UP | 5.1 min | -1.271% | — | In play | — |
| 12/16 8:54:23 AM | GBPUSD | UP | 5.6 min | — | — | In play | — |
| 12/16 8:44:57 AM | NATGAS | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | EURUSD | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | 10YRRATE | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | PALLADIUM | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | GOLD | UP | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 8:44:41 AM | 5YRRATE | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | 2YRRATE | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | COPPER | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:44:41 AM | HYPE | UP | 19 sec | -0.262% | 0¢ | ❌ Lost | $0.00 |
| 12/16 8:44:23 AM | ZEC | DOWN | 37 sec | +0.176% | 0¢ | ❌ Lost | $0.00 |
| 12/16 8:43:14 AM | USDJPY | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:42:42 AM | BRENT | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:42:42 AM | INX | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:42:26 AM | USDMXN | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:42:26 AM | WTI | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:41:20 AM | DOGE | UP | 3.7 min | -0.623% | 31¢ | ❌ Lost | -$0.15 |
| 12/16 8:41:20 AM | PLATINUM | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 8:41:20 AM | SILVER | UP | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:41:20 AM | NEAR | UP | 3.7 min | -0.721% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:40:45 AM | SOL | UP | 4.2 min | -0.664% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:40:45 AM | BNB | UP | 4.2 min | -0.559% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:40:29 AM | ETH | UP | 4.5 min | -0.722% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:40:13 AM | BTC | UP | 4.8 min | -0.652% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:39:37 AM | XRP | UP | 5.4 min | -0.703% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 8:29:52 AM | EURUSD | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
