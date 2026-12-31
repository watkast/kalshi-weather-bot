# 15-Minute 1¢ Study

*Updated Thu Dec 31, 5:28 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6860 finished bets | 1% | $140.70 | +19% | +2.05¢ | $120.90 / $19.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6479 | $72.90 | +11% |
| Momentum model ≥ 2%, hold to the close | 10649 | -$109.65 | -9% |
| Volatility model ≥ 2%, hold to the close | 12944 | -$120.50 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97820 | 97717 | 372 (0%) | 1.07% | -$6,558.30 (-56%) | Hold to the close: -$6,558.30 (-56%) |

*In play or awaiting result: 18. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 56935 | 4.5% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 56935 | 4.4% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 56935 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56935 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12944 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6860 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3965 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10649 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6479 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4201 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23541 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16456 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10859 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57194 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23133 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17390 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97717 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 372 | 0% | -$6,558.30 | -56% | — |
| Sell at 2¢ | 4243 | 4% | -$10,187.12 | -87% | 47 sec |
| Sell at 3¢ | 2844 | 3% | -$10,167.14 | -86% | 49 sec |
| Sell at 5¢ | 1884 | 2% | -$9,995.70 | -85% | 63 sec |
| Sell at 10¢ | 1115 | 1% | -$9,591.65 | -82% | 66 sec |
| Sell at 25¢ | 602 | 1% | -$8,835.68 | -75% | 81 sec |
| Sell at 50¢ | 383 | 0% | -$7,949.05 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5810 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 32190 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23532 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36169 | 96 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6386 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6380 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6375 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6366 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6363 | 25 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 6359 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6326 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6324 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6315 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3359 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3296 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3233 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2965 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2892 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2866 | 10 | 3% | 2% | -67% | -95% | -95% |
| NATGAS | 2811 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2790 | 8 | 2% | 1% | -73% | -80% | -80% |
| USDJPY | 2784 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2704 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2425 | 12 | 3% | 1% | -54% | -91% | -91% |
| USDCAD | 2281 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1975 | 6 | 3% | 1% | -72% | -86% | -86% |
| 30YRRATE | 840 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 805 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 802 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 719 | 4 | 3% | 2% | -48% | -68% | -68% |
| USDMXN | 614 | 2 | 2% | 1% | -70% | -82% | -82% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49389 | 206 | 5% | 2% | -51% | -87% | -86% |
| DOWN (bought NO) | 48328 | 166 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7603 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8608 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13890 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18786 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8245 | 34 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24421 | 72 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,611 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 5:28:50 AM | SILVER | DOWN | 69 sec | — | — | In play | — |
| 12/31 5:28:34 AM | SOL | DOWN | 85 sec | +0.239% | — | In play | — |
| 12/31 5:28:18 AM | NEAR | UP | 1.7 min | -0.432% | — | In play | — |
| 12/31 5:27:41 AM | BNB | UP | 2.3 min | -0.148% | — | In play | — |
| 12/31 5:27:41 AM | ZEC | UP | 2.3 min | -0.454% | — | In play | — |
| 12/31 5:27:25 AM | AUDUSD | UP | 2.6 min | — | — | In play | — |
| 12/31 5:26:53 AM | USDMXN | DOWN | 3.1 min | — | — | In play | — |
| 12/31 5:24:58 AM | ETH | UP | 5.0 min | -0.293% | — | In play | — |
| 12/31 5:24:42 AM | BTC | UP | 5.3 min | -0.260% | — | In play | — |
| 12/31 5:24:42 AM | XRP | UP | 5.3 min | -0.317% | — | In play | — |
| 12/31 5:22:23 AM | HYPE | UP | 7.6 min | -0.604% | — | In play | — |
| 12/31 5:21:18 AM | DOGE | UP | 8.7 min | -0.443% | — | In play | — |
| 12/31 12:59:25 AM | BTC | UP | 35 sec | -0.030% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:59:09 AM | GOLD | DOWN | 51 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:59:09 AM | USDMXN | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:58:38 AM | DOGE | UP | 81 sec | -0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:58:38 AM | HYPE | UP | 81 sec | -0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:58:18 AM | XRP | UP | 1.7 min | -0.157% | 2¢ | ❌ Lost | -$0.15 |
| 12/31 12:58:02 AM | 2YRRATE | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:46 AM | AUDUSD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:46 AM | GBPUSD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:46 AM | USDCAD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:30 AM | NATGAS | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:10 AM | 30YRRATE | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:10 AM | BNB | UP | 2.8 min | -0.212% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:57:10 AM | SILVER | UP | 2.8 min | — | 98¢ | ✅ Won | $13.85 |
| 12/31 12:56:54 AM | ETH | UP | 3.1 min | -0.216% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:56:54 AM | EURUSD | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 12:56:54 AM | NEAR | UP | 3.1 min | -0.733% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 12:56:54 AM | SOL | UP | 3.1 min | -0.321% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
