# 15-Minute 1¢ Study

*Updated Sun Dec 27, 12:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6570 finished bets | 1% | $157.75 | +22% | +2.40¢ | $94.50 / $63.25 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6211 | $86.50 | +13% |
| Volatility model ≥ 2%, hold to the close | 12355 | -$77.70 | -5% |
| Momentum model ≥ 2%, hold to the close | 10195 | -$114.05 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92656 | 92567 | 347 (0%) | 1.07% | -$6,282.95 (-56%) | Hold to the close: -$6,282.95 (-56%) |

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
| Volatility model | 54317 | 4.5% | 0.4% (221) | -642% | ❌ Worse |
| Momentum model | 54317 | 4.4% | 0.4% (221) | -667% | ❌ Worse |
| Mean-reversion model | 54317 | 7.9% | 0.4% (221) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54317 | 221 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12355 | 99 | -5% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6570 | 62 | +22% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3803 | 39 | +53% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10195 | 74 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6211 | 53 | +13% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4041 | 35 | +27% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22425 | 144 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15647 | 118 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10329 | 85 | -6% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54575 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92567 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 347 | 0% | -$6,282.95 | -56% | — |
| Sell at 2¢ | 3963 | 4% | -$9,662.57 | -87% | 47 sec |
| Sell at 3¢ | 2649 | 3% | -$9,659.84 | -87% | 49 sec |
| Sell at 5¢ | 1754 | 2% | -$9,524.85 | -85% | 63 sec |
| Sell at 10¢ | 1041 | 1% | -$9,175.24 | -82% | 66 sec |
| Sell at 25¢ | 567 | 1% | -$8,466.18 | -76% | 80 sec |
| Sell at 50¢ | 362 | 0% | -$7,633.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5336 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30286 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22487 | 82 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34443 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6097 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6094 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6082 | 27 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6072 | 27 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6070 | 24 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 6069 | 19 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6037 | 22 | 4% | 2% | -53% | -88% | -88% |
| BTC | 6030 | 32 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 6024 | 23 | 5% | 2% | -49% | -86% | -87% |
| WTI | 3183 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2641 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1807 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46752 | 190 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45815 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7325 | 27 | 2% | 1% | -29% | -82% | -81% |
| 0.05–0.1% | 8245 | 33 | 3% | 1% | -33% | -89% | -89% |
| 0.1–0.2% | 13235 | 46 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 17764 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7945 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23108 | 65 | 4% | 2% | -68% | -88% | -88% |
| Morning (6am–12pm) | 21670 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22465 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25324 | 73 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,587 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 11:59:50 PM | BNB | DOWN | 10 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:59:50 PM | ETH | DOWN | 10 sec | +0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:59:50 PM | HYPE | UP | 10 sec | -0.004% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:59:50 PM | XRP | DOWN | 10 sec | +0.037% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:58:57 PM | NEAR | UP | 62 sec | -0.143% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:58:13 PM | DOGE | DOWN | 1.8 min | +0.068% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:57:41 PM | ZEC | UP | 2.3 min | -0.182% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:43:38 PM | DOGE | DOWN | 82 sec | +0.072% | 4¢ | ❌ Lost | -$0.15 |
| 12/26 11:42:51 PM | XRP | DOWN | 2.1 min | +0.137% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:42:06 PM | BTC | DOWN | 2.9 min | +0.145% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:41:22 PM | HYPE | DOWN | 3.6 min | +0.305% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:39:19 PM | BNB | DOWN | 5.7 min | +0.207% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:38:33 PM | ETH | DOWN | 6.5 min | +0.297% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:38:33 PM | NEAR | DOWN | 6.5 min | +0.538% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:38:33 PM | ZEC | DOWN | 6.5 min | +0.516% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 11:36:29 PM | SOL | DOWN | 8.5 min | +0.442% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:29:15 PM | HYPE | DOWN | 44 sec | +0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:29:15 PM | ZEC | UP | 44 sec | -0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:29:01 PM | SOL | UP | 58 sec | -0.097% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:28:45 PM | XRP | DOWN | 74 sec | +0.075% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:28:29 PM | DOGE | DOWN | 1.5 min | +0.149% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:28:13 PM | ETH | DOWN | 1.8 min | +0.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:27:12 PM | BNB | DOWN | 2.8 min | +0.077% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:26:57 PM | NEAR | DOWN | 3.0 min | +0.383% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:14:35 PM | ZEC | UP | 24 sec | -0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/26 11:14:04 PM | DOGE | DOWN | 56 sec | +0.095% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 11:13:02 PM | HYPE | UP | 2.0 min | -0.184% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:12:48 PM | BNB | UP | 2.2 min | -0.124% | 4¢ | ❌ Lost | -$0.15 |
| 12/26 11:12:48 PM | XRP | UP | 2.2 min | -0.187% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 11:12:21 PM | ETH | UP | 2.6 min | -0.106% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
