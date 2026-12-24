# 15-Minute 1¢ Study

*Updated Thu Dec 24, 10:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6326 finished bets | 1% | $185.05 | +27% | +2.93¢ | $80.45 / $104.60 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6011 | $107.50 | +17% |
| Volatility model ≥ 2%, hold to the close | 11900 | -$36.65 | -3% |
| Momentum model ≥ 2%, hold to the close | 9876 | -$77.45 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90473 | 90384 | 340 (0%) | 1.07% | -$6,141.55 (-56%) | Hold to the close: -$6,141.55 (-56%) |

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
| Volatility model | 52384 | 4.5% | 0.4% (217) | -635% | ❌ Worse |
| Momentum model | 52384 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52384 | 7.9% | 0.4% (217) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52384 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11900 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6326 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3662 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9876 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6011 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3906 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21609 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15061 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9947 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52641 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21555 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16188 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90384 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,141.55 | -56% | — |
| Sell at 2¢ | 3851 | 4% | -$9,494.29 | -87% | 47 sec |
| Sell at 3¢ | 2576 | 3% | -$9,490.91 | -87% | 49 sec |
| Sell at 5¢ | 1713 | 2% | -$9,354.10 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$9,006.66 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,311.81 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,503.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5159 | 21 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 29551 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 21988 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33671 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5883 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5876 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5866 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5861 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5856 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5855 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5821 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5816 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5807 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3117 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3113 | 11 | 4% | 2% | -56% | -79% | -80% |
| SILVER | 3045 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2776 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2723 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2691 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2631 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2618 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2599 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2531 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2241 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2104 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1743 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 792 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 772 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 755 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 684 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 481 | 1 | 1% | 0% | -81% | -80% | -80% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45682 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44702 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7038 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7923 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12726 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17108 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7786 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21153 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,324 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 10:44:56 AM | COPPER | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:56 AM | GOLD | DOWN | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:44:56 AM | PLATINUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:35 AM | 10YRRATE | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:35 AM | 5YRRATE | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:35 AM | EURUSD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:35 AM | NATGAS | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:35 AM | XRP | DOWN | 24 sec | +0.049% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:44:03 AM | SILVER | UP | 56 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:43:47 AM | BNB | DOWN | 73 sec | -0.081% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:43:47 AM | GBPUSD | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:43:26 AM | ETH | DOWN | 1.6 min | +0.199% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:43:26 AM | NEAR | DOWN | 1.6 min | +0.248% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:43:10 AM | 2YRRATE | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:43:10 AM | AUDUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:42:54 AM | BTC | DOWN | 2.1 min | +0.288% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:42:54 AM | HYPE | UP | 2.1 min | -0.365% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:42:54 AM | USDCAD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:42:38 AM | PALLADIUM | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:42:38 AM | SOL | DOWN | 2.4 min | +0.301% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:42:18 AM | DOGE | DOWN | 2.7 min | +0.335% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:40:23 AM | INX | UP | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:39:59 AM | ZEC | DOWN | 5.0 min | +1.875% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:39:14 AM | BRENT | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:39:14 AM | WTI | UP | 5.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 10:29:48 AM | BNB | UP | 12 sec | -0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:29:48 AM | ETH | UP | 12 sec | -0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:29:33 AM | BTC | UP | 26 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:29:33 AM | COPPER | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:29:33 AM | GOLD | UP | 26 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
