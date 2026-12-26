# 15-Minute 1¢ Study

*Updated Sat Dec 26, 3:25 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6529 finished bets | 1% | $161.80 | +23% | +2.48¢ | $97.05 / $64.75 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6181 | $89.05 | +14% |
| Volatility model ≥ 2%, hold to the close | 12299 | -$71.85 | -5% |
| Momentum model ≥ 2%, hold to the close | 10151 | -$109.70 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92367 | 92276 | 346 (0%) | 1.07% | -$6,269.05 (-56%) | Hold to the close: -$6,269.05 (-56%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 54026 | 4.5% | 0.4% (220) | -642% | ❌ Worse |
| Momentum model | 54026 | 4.4% | 0.4% (220) | -666% | ❌ Worse |
| Mean-reversion model | 54026 | 7.9% | 0.4% (220) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54026 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12299 | 99 | -5% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6529 | 62 | +23% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3782 | 39 | +54% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10151 | 74 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6181 | 53 | +14% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4018 | 35 | +27% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22322 | 144 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15572 | 118 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10278 | 85 | -6% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54284 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92276 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,269.05 | -56% | — |
| Sell at 2¢ | 3948 | 4% | -$9,638.57 | -87% | 47 sec |
| Sell at 3¢ | 2635 | 3% | -$9,637.40 | -87% | 49 sec |
| Sell at 5¢ | 1747 | 2% | -$9,501.50 | -85% | 63 sec |
| Sell at 10¢ | 1038 | 1% | -$9,151.27 | -82% | 66 sec |
| Sell at 25¢ | 566 | 1% | -$8,441.59 | -76% | 80 sec |
| Sell at 50¢ | 361 | 0% | -$7,612.30 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5326 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30195 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22408 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34332 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6064 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6061 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6051 | 27 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6041 | 24 | 5% | 2% | -48% | -87% | -87% |
| BNB | 6039 | 27 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 6036 | 19 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6002 | 21 | 4% | 2% | -55% | -88% | -88% |
| BTC | 6000 | 32 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 5990 | 23 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 46611 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45665 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7267 | 27 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 8173 | 33 | 3% | 1% | -32% | -90% | -89% |
| 0.1–0.2% | 13136 | 45 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17705 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7942 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23108 | 65 | 4% | 2% | -68% | -88% | -88% |
| Morning (6am–12pm) | 21670 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22379 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25119 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,540 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 3:25:10 PM | ETH | UP | 4.8 min | -0.184% | — | In play | — |
| 12/26 3:25:10 PM | NEAR | UP | 4.8 min | -0.526% | — | In play | — |
| 12/26 3:14:49 PM | ZEC | DOWN | 10 sec | +0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/26 3:14:28 PM | BNB | DOWN | 32 sec | -0.021% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 3:14:12 PM | SOL | DOWN | 48 sec | +0.070% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 3:14:12 PM | XRP | DOWN | 48 sec | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 3:13:56 PM | HYPE | UP | 64 sec | -0.209% | 0¢ | ❌ Lost | $0.00 |
| 12/26 3:13:19 PM | DOGE | DOWN | 1.7 min | +0.110% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 3:08:37 PM | NEAR | DOWN | 6.4 min | +0.555% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 3:08:21 PM | BTC | DOWN | 6.6 min | +0.329% | 9¢ | ❌ Lost | -$0.15 |
| 12/26 3:06:43 PM | ETH | DOWN | 8.3 min | +0.366% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 2:59:50 PM | ZEC | UP | 10 sec | -0.027% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 2:59:11 PM | BTC | DOWN | 49 sec | +0.063% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 2:59:11 PM | DOGE | DOWN | 49 sec | +0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/26 2:57:32 PM | HYPE | DOWN | 2.5 min | +0.137% | 75¢ | ❌ Lost | -$0.15 |
| 12/26 2:57:32 PM | NEAR | DOWN | 2.5 min | +0.233% | 4¢ | ❌ Lost | -$0.15 |
| 12/26 2:57:32 PM | SOL | DOWN | 2.5 min | +0.148% | 3¢ | ❌ Lost | -$0.15 |
| 12/26 2:57:11 PM | ETH | DOWN | 2.8 min | +0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:56:55 PM | BNB | DOWN | 3.1 min | +0.015% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:56:39 PM | XRP | DOWN | 3.4 min | +0.150% | 3¢ | ❌ Lost | -$0.15 |
| 12/26 2:44:56 PM | BTC | UP | 4 sec | -0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/26 2:44:56 PM | HYPE | DOWN | 4 sec | -0.020% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 2:44:21 PM | DOGE | DOWN | 39 sec | +0.076% | 0¢ | ❌ Lost | $0.00 |
| 12/26 2:44:05 PM | ZEC | DOWN | 55 sec | +0.114% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:43:49 PM | BNB | DOWN | 71 sec | +0.043% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:42:47 PM | NEAR | DOWN | 2.2 min | +0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:41:57 PM | SOL | DOWN | 3.0 min | +0.223% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:41:41 PM | ETH | DOWN | 3.3 min | +0.188% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:41:25 PM | XRP | DOWN | 3.6 min | +0.200% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 2:27:20 PM | NEAR | UP | 2.6 min | -0.496% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
