# 15-Minute 1¢ Study

*Updated Mon Nov 30, 1:03 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5245 finished bets | 1% | $201.05 | +35% | +3.83¢ | $94.85 / $106.20 |

*Expect about **83 buys a day** (~$12.38/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4961 | $103.95 | +20% |
| Volatility model ≥ 2%, hold to the close | 9765 | $2.20 | +0% |
| Momentum model ≥ 2%, hold to the close | 8120 | -$50.60 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71590 | 71553 | 263 (0%) | 1.07% | -$4,967.15 (-57%) | Hold to the close: -$4,967.15 (-57%) |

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
| Volatility model | 42404 | 4.6% | 0.4% (171) | -664% | ❌ Worse |
| Momentum model | 42404 | 4.5% | 0.4% (171) | -687% | ❌ Worse |
| Mean-reversion model | 42404 | 7.9% | 0.4% (171) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42404 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9765 | 83 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5245 | 55 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3040 | 34 | +67% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8120 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4961 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3238 | 30 | +35% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17391 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12116 | 95 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8038 | 68 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42616 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16971 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11966 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71553 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,967.15 | -57% | — |
| Sell at 2¢ | 2935 | 4% | -$7,564.05 | -87% | 47 sec |
| Sell at 3¢ | 1979 | 3% | -$7,555.34 | -87% | 49 sec |
| Sell at 5¢ | 1335 | 2% | -$7,431.40 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,144.88 | -83% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,598.13 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,982.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3750 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23197 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17760 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26833 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4773 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4755 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4751 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4741 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4741 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4735 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4713 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4705 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4702 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2501 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2488 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2445 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2211 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2175 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2117 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2099 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2075 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2058 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2003 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1651 | 7 | 2% | 1% | -60% | -91% | -91% |
| USDCAD | 1543 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1166 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 569 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 533 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 529 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 518 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 159 | 1 | 2% | 1% | -41% | -97% | -97% |
| USDMXN | 97 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36431 | 136 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35122 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6163 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6768 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10568 | 37 | 5% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13439 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5663 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17018 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17581 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19894 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,175 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/30 12:59:52 PM | INX | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:52 PM | GOLD | UP | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:59:36 PM | DOGE | UP | 23 sec | -0.144% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:59:36 PM | EURUSD | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:36 PM | NEAR | UP | 23 sec | -0.215% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:59:20 PM | BTC | UP | 40 sec | -0.138% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:59:20 PM | SOL | UP | 40 sec | -0.084% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:59:20 PM | BNB | UP | 40 sec | -0.064% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:20 PM | HYPE | UP | 40 sec | -0.084% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:20 PM | XRP | UP | 40 sec | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:20 PM | WTI | DOWN | 40 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:20 PM | AUDUSD | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:59:02 PM | ETH | UP | 58 sec | -0.164% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:56:05 PM | PLATINUM | DOWN | 3.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 11/30 12:54:43 PM | ZEC | DOWN | 5.3 min | +0.960% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:45 PM | AUDUSD | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:30 PM | BTC | UP | 29 sec | -0.042% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:30 PM | BRENT | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:30 PM | BNB | DOWN | 29 sec | -0.033% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:14 PM | ETH | UP | 46 sec | -0.069% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:14 PM | USDJPY | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:44:14 PM | PALLADIUM | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:43:58 PM | INX | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:43:58 PM | 10YRRATE | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:43:58 PM | 30YRRATE | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:43:42 PM | USDCAD | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:43:42 PM | HYPE | UP | 78 sec | -0.194% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:42:27 PM | 2YRRATE | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:41:40 PM | NEAR | UP | 3.3 min | -0.766% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:41:24 PM | SOL | UP | 3.6 min | -0.403% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
