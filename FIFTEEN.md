# 15-Minute 1¢ Study

*Updated Fri Dec 4, 2:49 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5323 finished bets | 1% | $206.80 | +36% | +3.89¢ | $89.90 / $116.90 |

*Expect about **79 buys a day** (~$11.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5043 | $95.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 9916 | $12.20 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5323 | -$51.95 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73063 | 73012 | 269 (0%) | 1.07% | -$5,065.40 (-57%) | Hold to the close: -$5,065.40 (-57%) |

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
| Volatility model | 43030 | 4.6% | 0.4% (173) | -664% | ❌ Worse |
| Momentum model | 43030 | 4.5% | 0.4% (173) | -687% | ❌ Worse |
| Mean-reversion model | 43030 | 7.9% | 0.4% (173) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43030 | 173 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9916 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5323 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3082 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8253 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5043 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3288 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17654 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12311 | 97 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8170 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43242 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17409 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12361 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73012 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,065.40 | -57% | — |
| Sell at 2¢ | 3002 | 4% | -$7,728.88 | -88% | 47 sec |
| Sell at 3¢ | 2027 | 3% | -$7,718.87 | -87% | 49 sec |
| Sell at 5¢ | 1370 | 2% | -$7,590.90 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,303.55 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,743.21 | -76% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,096.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3874 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23667 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18103 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27355 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4843 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4824 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4820 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4811 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4810 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4805 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4780 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4776 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4773 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2559 | 9 | 5% | 2% | -57% | -83% | -85% |
| WTI | 2549 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2502 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2268 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2231 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2165 | 8 | 2% | 1% | -66% | -96% | -95% |
| COPPER | 2149 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2129 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2103 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2058 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1711 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1598 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1221 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 596 | 2 | 3% | 1% | -69% | -79% | -77% |
| 30YRRATE | 557 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 546 | 4 | 4% | 2% | -32% | -59% | -59% |
| 5YRRATE | 540 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 127 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37139 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35873 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6229 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6841 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10690 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13646 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5821 | 26 | 7% | 3% | -53% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18277 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,123 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 2:44:55 AM | COPPER | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:55 AM | HYPE | UP | 5 sec | -0.241% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:44:39 AM | BTC | UP | 21 sec | -0.137% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:44:39 AM | USDCAD | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:24 AM | EURUSD | UP | 35 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:07 AM | ETH | DOWN | 52 sec | +0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:44:07 AM | SOL | UP | 52 sec | -0.158% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:07 AM | BNB | DOWN | 52 sec | +0.089% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:51 AM | WTI | DOWN | 68 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:51 AM | 10YRRATE | DOWN | 68 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:51 AM | BRENT | DOWN | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:35 AM | DOGE | DOWN | 84 sec | +0.275% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:35 AM | NEAR | UP | 84 sec | -0.585% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:35 AM | 30YRRATE | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:19 AM | XRP | UP | 1.7 min | -0.402% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:00 AM | USDMXN | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:41:24 AM | GOLD | DOWN | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:41:08 AM | AUDUSD | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:40:20 AM | PLATINUM | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:38:56 AM | ZEC | DOWN | 6.0 min | +2.357% | 1¢ | ❌ Lost | $0.00 |
| 12/4 2:29:49 AM | 10YRRATE | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:29:49 AM | GOLD | UP | 11 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:29:49 AM | SOL | DOWN | 11 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:29:49 AM | PALLADIUM | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:29:34 AM | DOGE | DOWN | 26 sec | -0.005% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:29:34 AM | NEAR | DOWN | 26 sec | +0.091% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:29:34 AM | BTC | UP | 26 sec | -0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:29:34 AM | ETH | DOWN | 26 sec | +0.070% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:29:34 AM | XRP | UP | 26 sec | -0.182% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:29:34 AM | BNB | DOWN | 26 sec | +0.062% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
