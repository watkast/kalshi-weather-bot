# 15-Minute 1¢ Study

*Updated Tue Dec 22, 1:17 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6182 finished bets | 1% | $186.65 | +28% | +3.02¢ | $87.35 / $99.30 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5876 | $107.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 11608 | -$29.85 | -2% |
| Momentum model ≥ 2%, hold to the close | 9645 | -$65.50 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87351 | 87262 | 329 (0%) | 1.07% | -$5,914.55 (-56%) | Hold to the close: -$5,914.55 (-56%) |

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
| Volatility model | 50958 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 50958 | 4.4% | 0.4% (211) | -665% | ❌ Worse |
| Mean-reversion model | 50958 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50958 | 211 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11608 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6182 | 61 | +28% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3580 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9645 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5876 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3821 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21023 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14639 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9667 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51215 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20661 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15386 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87262 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,914.55 | -56% | — |
| Sell at 2¢ | 3698 | 4% | -$9,181.07 | -87% | 47 sec |
| Sell at 3¢ | 2474 | 3% | -$9,177.69 | -87% | 49 sec |
| Sell at 5¢ | 1654 | 2% | -$9,039.45 | -86% | 63 sec |
| Sell at 10¢ | 991 | 1% | -$8,704.34 | -83% | 65 sec |
| Sell at 25¢ | 541 | 1% | -$8,029.84 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,239.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4950 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28531 | 147 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21280 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32487 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5724 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5717 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5704 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5702 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5700 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5695 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5665 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5657 | 30 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 5651 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2997 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2994 | 10 | 6% | 2% | -59% | -82% | -83% |
| SILVER | 2922 | 11 | 5% | 2% | -55% | -84% | -85% |
| PLATINUM | 2666 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2617 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2586 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2524 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2516 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2499 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2431 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2126 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2005 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1628 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 738 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 731 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 711 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 656 | 4 | 3% | 1% | -43% | -66% | -66% |
| USDMXN | 408 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 292 | 1 | 3% | 1% | -68% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44178 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43084 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6907 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7756 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12382 | 44 | 4% | 2% | -51% | -89% | -89% |
| 0.2–0.5% | 16610 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7500 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21954 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20377 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21001 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,363 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 1:14:55 AM | USDMXN | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:14:55 AM | AUDUSD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:14:39 AM | USDJPY | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:14:21 AM | ZEC | DOWN | 38 sec | +0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:14:05 AM | XRP | UP | 54 sec | -0.081% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:49 AM | PALLADIUM | UP | 70 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:49 AM | BNB | UP | 70 sec | -0.173% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:13:49 AM | ETH | UP | 70 sec | -0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:33 AM | HYPE | UP | 87 sec | -0.199% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:33 AM | DOGE | UP | 87 sec | -0.132% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:33 AM | BTC | UP | 87 sec | -0.112% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:13 AM | COPPER | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:12:26 AM | NATGAS | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:12:26 AM | 30YRRATE | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:11:18 AM | USDCAD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:11:18 AM | NEAR | UP | 3.7 min | -0.482% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:10:59 AM | SILVER | UP | 4.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:10:59 AM | GOLD | UP | 4.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:10:43 AM | PLATINUM | UP | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:10:11 AM | GBPUSD | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:09:05 AM | SOL | UP | 5.9 min | -0.436% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:08:15 AM | EURUSD | DOWN | 6.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:59:43 AM | DOGE | UP | 17 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:43 AM | ETH | DOWN | 17 sec | +0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:11 AM | XRP | DOWN | 49 sec | +0.121% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:11 AM | SILVER | DOWN | 49 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:11 AM | SOL | DOWN | 49 sec | +0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:11 AM | ZEC | DOWN | 49 sec | +0.113% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:59:11 AM | GOLD | DOWN | 49 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:11 AM | BTC | DOWN | 49 sec | +0.147% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
