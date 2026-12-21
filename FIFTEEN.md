# 15-Minute 1¢ Study

*Updated Mon Dec 21, 9:19 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6154 finished bets | 1% | $189.35 | +28% | +3.08¢ | $88.85 / $100.50 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5853 | $109.25 | +18% |
| Volatility model ≥ 2%, hold to the close | 11562 | -$38.90 | -3% |
| Momentum model ≥ 2%, hold to the close | 9602 | -$61.15 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86785 | 86704 | 326 (0%) | 1.07% | -$5,888.75 (-56%) | Hold to the close: -$5,888.75 (-56%) |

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
| Volatility model | 50725 | 4.5% | 0.4% (208) | -644% | ❌ Worse |
| Momentum model | 50725 | 4.4% | 0.4% (208) | -668% | ❌ Worse |
| Mean-reversion model | 50725 | 7.9% | 0.4% (208) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50725 | 208 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11562 | 95 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6154 | 61 | +28% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3570 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9602 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5853 | 52 | +18% | -74% | -75% | -71% |
| Momentum model ≥ 10% | 3808 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20928 | 135 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14582 | 111 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9634 | 81 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50982 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20504 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15218 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86704 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 326 | 0% | -$5,888.75 | -56% | — |
| Sell at 2¢ | 3672 | 4% | -$9,120.03 | -87% | 47 sec |
| Sell at 3¢ | 2455 | 3% | -$9,117.30 | -87% | 49 sec |
| Sell at 5¢ | 1642 | 2% | -$8,979.45 | -86% | 63 sec |
| Sell at 10¢ | 984 | 1% | -$8,645.71 | -83% | 65 sec |
| Sell at 25¢ | 536 | 1% | -$7,978.59 | -76% | 80 sec |
| Sell at 50¢ | 339 | 0% | -$7,198.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4925 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28348 | 146 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21121 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32296 | 85 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5697 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5691 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5679 | 25 | 7% | 3% | -44% | -82% | -82% |
| DOGE | 5675 | 18 | 5% | 2% | -59% | -86% | -86% |
| SOL | 5674 | 22 | 5% | 2% | -49% | -86% | -87% |
| BNB | 5670 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5641 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5630 | 29 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5625 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2978 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2968 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2902 | 11 | 5% | 2% | -54% | -84% | -85% |
| PLATINUM | 2647 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2596 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2564 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2506 | 7 | 2% | 1% | -74% | -82% | -81% |
| USDJPY | 2496 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2480 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2412 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2103 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1984 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1611 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 728 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 723 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 702 | 3 | 3% | 2% | -60% | -95% | -96% |
| 2YRRATE | 650 | 4 | 3% | 1% | -43% | -66% | -65% |
| USDMXN | 393 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 279 | 1 | 3% | 1% | -67% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43879 | 177 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 42825 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6884 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7717 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12313 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16526 | 78 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7482 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20135 | 93 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,372 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 9:14:51 AM | WTI | UP | 8 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:14:51 AM | BNB | DOWN | 8 sec | -0.018% | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:14:51 AM | USDJPY | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:51 AM | 5YRRATE | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:34 AM | PLATINUM | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:18 AM | NEAR | UP | 41 sec | -0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:14:18 AM | COPPER | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:02 AM | DOGE | UP | 57 sec | -0.123% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:02 AM | INX | UP | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:02 AM | 10YRRATE | UP | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:02 AM | GBPUSD | DOWN | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:14:02 AM | AUDUSD | UP | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:13:46 AM | BRENT | UP | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:13:29 AM | 30YRRATE | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:13:13 AM | XRP | DOWN | 1.8 min | +0.120% | 4¢ | ❌ Lost | -$0.15 |
| 12/21 9:12:40 AM | USDMXN | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:12:40 AM | ETH | UP | 2.3 min | -0.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 9:12:22 AM | PALLADIUM | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:10:45 AM | HYPE | UP | 4.2 min | -0.505% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 9:10:45 AM | USDCAD | DOWN | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 9:09:37 AM | EURUSD | UP | 5.4 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/21 8:59:48 AM | NEAR | DOWN | 11 sec | +0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:59:31 AM | USDJPY | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:59:15 AM | BTC | DOWN | 44 sec | +0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:59:15 AM | SOL | DOWN | 44 sec | +0.210% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:59:15 AM | PALLADIUM | DOWN | 44 sec | — | 9¢ | ✅ Won | $13.85 |
| 12/21 8:58:59 AM | SILVER | DOWN | 60 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:58:59 AM | WTI | UP | 60 sec | — | 48¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:59 AM | XRP | DOWN | 60 sec | +0.120% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:59 AM | BRENT | UP | 60 sec | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
