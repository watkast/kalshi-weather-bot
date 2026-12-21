# 15-Minute 1¢ Study

*Updated Mon Dec 21, 9:08 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6152 finished bets | 1% | $189.50 | +29% | +3.08¢ | $89.00 / $100.50 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5851 | $109.40 | +18% |
| Volatility model ≥ 2%, hold to the close | 11559 | -$38.60 | -3% |
| Momentum model ≥ 2%, hold to the close | 9600 | -$61.00 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86764 | 86683 | 326 (0%) | 1.07% | -$5,886.05 (-56%) | Hold to the close: -$5,886.05 (-56%) |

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
| Volatility model | 50719 | 4.5% | 0.4% (208) | -643% | ❌ Worse |
| Momentum model | 50719 | 4.4% | 0.4% (208) | -668% | ❌ Worse |
| Mean-reversion model | 50719 | 7.9% | 0.4% (208) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50719 | 208 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11559 | 95 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6152 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3569 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9600 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5851 | 52 | +18% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3807 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20923 | 135 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14578 | 111 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9632 | 81 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50976 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20499 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15208 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86683 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 326 | 0% | -$5,886.05 | -56% | — |
| Sell at 2¢ | 3670 | 4% | -$9,117.85 | -87% | 47 sec |
| Sell at 3¢ | 2454 | 3% | -$9,114.99 | -87% | 49 sec |
| Sell at 5¢ | 1642 | 2% | -$8,976.75 | -86% | 63 sec |
| Sell at 10¢ | 984 | 1% | -$8,643.01 | -83% | 65 sec |
| Sell at 25¢ | 536 | 1% | -$7,975.89 | -76% | 80 sec |
| Sell at 50¢ | 339 | 0% | -$7,195.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4924 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28343 | 146 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21118 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32284 | 85 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5696 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5691 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5678 | 25 | 7% | 3% | -44% | -82% | -82% |
| DOGE | 5674 | 18 | 5% | 2% | -59% | -86% | -86% |
| SOL | 5674 | 22 | 5% | 2% | -49% | -86% | -87% |
| BNB | 5669 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5640 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5630 | 29 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5624 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2977 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2968 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2902 | 11 | 5% | 2% | -54% | -84% | -85% |
| PLATINUM | 2646 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2595 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2563 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2505 | 7 | 2% | 1% | -74% | -82% | -81% |
| USDJPY | 2495 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2480 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2411 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2102 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1983 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1610 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 727 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 722 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 701 | 3 | 3% | 2% | -60% | -95% | -96% |
| 2YRRATE | 650 | 4 | 3% | 1% | -43% | -66% | -65% |
| USDMXN | 392 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 278 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43865 | 177 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 42818 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6883 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7717 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12310 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16525 | 78 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7481 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20114 | 93 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,377 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 8:59:48 AM | NEAR | DOWN | 11 sec | +0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:59:31 AM | USDJPY | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:59:15 AM | BTC | DOWN | 44 sec | +0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:59:15 AM | SOL | DOWN | 44 sec | +0.210% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:59:15 AM | PALLADIUM | DOWN | 44 sec | — | 9¢ | ✅ Won | $13.85 |
| 12/21 8:58:59 AM | SILVER | DOWN | 60 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:58:59 AM | WTI | UP | 60 sec | — | 48¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:59 AM | XRP | DOWN | 60 sec | +0.120% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:59 AM | BRENT | UP | 60 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:42 AM | AUDUSD | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:42 AM | BNB | DOWN | 78 sec | +0.171% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:58:42 AM | ETH | DOWN | 78 sec | +0.140% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:57:22 AM | GOLD | DOWN | 2.6 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/21 8:57:22 AM | HYPE | UP | 2.6 min | -0.405% | 1¢ | ❌ Lost | $0.00 |
| 12/21 8:57:04 AM | ZEC | DOWN | 2.9 min | +0.559% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 8:56:16 AM | USDCAD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:55:37 AM | INX | DOWN | 4.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 8:55:21 AM | PLATINUM | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:54:33 AM | USDMXN | UP | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:44:49 AM | PLATINUM | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:44:33 AM | SOL | DOWN | 27 sec | +0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:44:15 AM | NEAR | UP | 44 sec | -0.256% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:44:15 AM | USDJPY | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:43:59 AM | HYPE | DOWN | 60 sec | +0.235% | 0¢ | ❌ Lost | $0.00 |
| 12/21 8:43:59 AM | EURUSD | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:43:43 AM | GBPUSD | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:43:43 AM | INX | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:43:43 AM | 2YRRATE | DOWN | 76 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 8:43:27 AM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 8:43:27 AM | ETH | DOWN | 1.6 min | +0.189% | 29¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
