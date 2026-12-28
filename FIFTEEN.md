# 15-Minute 1¢ Study

*Updated Sun Dec 27, 7:01 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6654 finished bets | 1% | $147.55 | +20% | +2.22¢ | $104.00 / $43.55 |

*Expect about **73 buys a day** (~$10.99/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6287 | $77.95 | +12% |
| Volatility model ≥ 2%, hold to the close | 12508 | -$96.90 | -7% |
| Momentum model ≥ 2%, hold to the close | 10318 | -$128.90 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93363 | 93274 | 348 (0%) | 1.07% | -$6,351.45 (-57%) | Hold to the close: -$6,351.45 (-57%) |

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
| Volatility model | 54917 | 4.5% | 0.4% (222) | -644% | ❌ Worse |
| Momentum model | 54917 | 4.4% | 0.4% (222) | -668% | ❌ Worse |
| Mean-reversion model | 54917 | 7.9% | 0.4% (222) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54917 | 222 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12508 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6654 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3847 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10318 | 74 | -11% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6287 | 53 | +12% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4086 | 35 | +25% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22703 | 145 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15845 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10468 | 85 | -7% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55175 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21805 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16294 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93274 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,351.45 | -57% | — |
| Sell at 2¢ | 4011 | 4% | -$9,732.59 | -87% | 47 sec |
| Sell at 3¢ | 2689 | 3% | -$9,726.74 | -87% | 49 sec |
| Sell at 5¢ | 1777 | 2% | -$9,592.40 | -85% | 63 sec |
| Sell at 10¢ | 1053 | 1% | -$9,242.02 | -82% | 65 sec |
| Sell at 25¢ | 572 | 1% | -$8,518.13 | -76% | 80 sec |
| Sell at 50¢ | 364 | 0% | -$7,688.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5398 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30594 | 153 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 22629 | 83 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34638 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6161 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6158 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6150 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6141 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6136 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6136 | 24 | 5% | 2% | -49% | -87% | -87% |
| XRP | 6104 | 22 | 4% | 2% | -54% | -88% | -88% |
| BTC | 6097 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6092 | 23 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3192 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3129 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3058 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2783 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2743 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2710 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2647 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2639 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2633 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2542 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2257 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2123 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1815 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 493 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47125 | 191 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46149 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7392 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8325 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13400 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 17985 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8012 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23265 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25403 | 73 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,671 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 6:59:51 PM | NATGAS | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:59:51 PM | ZEC | UP | 8 sec | +0.010% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:59:35 PM | HYPE | DOWN | 25 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:59:14 PM | EURUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:58:26 PM | DOGE | UP | 1.6 min | -0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:59 PM | BTC | UP | 3.0 min | -0.301% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:59 PM | WTI | DOWN | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:59 PM | XRP | UP | 3.0 min | -0.267% | 2¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:43 PM | BRENT | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:43 PM | ETH | UP | 3.3 min | -0.303% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:43 PM | USDMXN | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:27 PM | BNB | UP | 3.5 min | -0.315% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:27 PM | GBPUSD | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:27 PM | NEAR | UP | 3.5 min | -0.686% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:56:11 PM | SOL | UP | 3.8 min | -0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:54:28 PM | GOLD | UP | 5.5 min | — | 70¢ | ❌ Lost | -$0.15 |
| 12/27 6:54:12 PM | SILVER | UP | 5.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:44:45 PM | DOGE | UP | 14 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:45 PM | HYPE | UP | 14 sec | -0.113% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:45 PM | ZEC | UP | 14 sec | -0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:29 PM | BTC | UP | 30 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:29 PM | NEAR | DOWN | 30 sec | +0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:29 PM | SOL | UP | 30 sec | -0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:13 PM | BNB | UP | 46 sec | -0.132% | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:44:13 PM | XRP | UP | 46 sec | -0.115% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:43:57 PM | ETH | UP | 63 sec | -0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:43:57 PM | NATGAS | DOWN | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 6:43:57 PM | SILVER | UP | 63 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 6:43:35 PM | GOLD | UP | 84 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 6:42:47 PM | EURUSD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
