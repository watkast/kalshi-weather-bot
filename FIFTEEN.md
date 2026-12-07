# 15-Minute 1¢ Study

*Updated Mon Dec 7, 8:54 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5427 finished bets | 1% | $209.85 | +36% | +3.87¢ | $84.05 / $125.80 |

*Expect about **77 buys a day** (~$11.57/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5171 | $95.00 | +17% |
| Volatility model ≥ 2%, hold to the close | 10195 | -$8.45 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5427 | -$49.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75532 | 75481 | 274 (0%) | 1.07% | -$5,283.85 (-58%) | Hold to the close: -$5,283.85 (-58%) |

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
| Volatility model | 44710 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44710 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44710 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44710 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10195 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5427 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3130 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8499 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5171 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3356 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18335 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12746 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8428 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44922 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17862 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12697 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75481 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,283.85 | -58% | — |
| Sell at 2¢ | 3127 | 4% | -$7,984.83 | -88% | 47 sec |
| Sell at 3¢ | 2091 | 3% | -$7,982.36 | -88% | 49 sec |
| Sell at 5¢ | 1407 | 2% | -$7,855.30 | -86% | 63 sec |
| Sell at 10¢ | 851 | 1% | -$7,571.04 | -83% | 65 sec |
| Sell at 25¢ | 463 | 1% | -$6,985.32 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,330.60 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4058 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24586 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18673 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28151 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5025 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5013 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5006 | 20 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5000 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4998 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4991 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4966 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4962 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4961 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2622 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2610 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2557 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2325 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2278 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2217 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2195 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2174 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2163 | 11 | 3% | 1% | -53% | -78% | -78% |
| PALLADIUM | 2107 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1762 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1651 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1283 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 609 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 570 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 556 | 4 | 4% | 2% | -33% | -60% | -59% |
| 5YRRATE | 552 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 176 | 1 | 3% | 1% | -47% | -94% | -96% |
| USDMXN | 152 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38369 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37112 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6286 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6921 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10857 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14208 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6635 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18787 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17576 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20845 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,282 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/7 8:44:52 AM | PLATINUM | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:44:52 AM | COPPER | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:44:36 AM | 5YRRATE | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:44:36 AM | NATGAS | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:44:36 AM | WTI | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:44:36 AM | AUDUSD | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:44:36 AM | SILVER | UP | 23 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 8:43:55 AM | INX | UP | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:43:55 AM | PALLADIUM | UP | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:43:38 AM | GOLD | UP | 81 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 8:43:03 AM | USDCAD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:41:56 AM | HYPE | DOWN | 3.1 min | +0.784% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:39:24 AM | ZEC | DOWN | 5.6 min | +1.711% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:38:17 AM | BTC | DOWN | 6.7 min | +1.410% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:38:02 AM | NEAR | DOWN | 7.0 min | +1.617% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:38:02 AM | XRP | DOWN | 7.0 min | +1.435% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:37:44 AM | DOGE | DOWN | 7.3 min | +1.144% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:37:44 AM | SOL | DOWN | 7.3 min | +1.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:37:28 AM | BNB | DOWN | 7.5 min | +1.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:36:35 AM | ETH | DOWN | 8.4 min | +1.356% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 8:29:59 AM | BRENT | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:29:59 AM | WTI | DOWN | 0 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 8:29:59 AM | ZEC | UP | 0 sec | -0.080% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:29:59 AM | SILVER | UP | 0 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 8:29:27 AM | NEAR | DOWN | 32 sec | +0.123% | 0¢ | ❌ Lost | $0.00 |
| 12/7 8:29:27 AM | INX | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:29:27 AM | NATGAS | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:29:27 AM | COPPER | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 8:29:27 AM | XRP | UP | 32 sec | -0.152% | 0¢ | ❌ Lost | $0.00 |
| 12/7 8:28:52 AM | USDCAD | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
