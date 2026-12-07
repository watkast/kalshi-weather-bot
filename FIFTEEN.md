# 15-Minute 1¢ Study

*Updated Mon Dec 7, 12:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5424 finished bets | 1% | $210.30 | +36% | +3.88¢ | $84.20 / $126.10 |

*Expect about **77 buys a day** (~$11.62/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5169 | $95.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 10174 | -$5.45 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5424 | -$48.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75375 | 75324 | 274 (0%) | 1.07% | -$5,264.50 (-58%) | Hold to the close: -$5,264.50 (-58%) |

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
| Volatility model | 44643 | 4.5% | 0.4% (178) | -654% | ❌ Worse |
| Momentum model | 44643 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44643 | 7.9% | 0.4% (178) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44643 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10174 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5424 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3130 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8487 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5169 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3356 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18297 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12724 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8415 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44855 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17819 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12650 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75324 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,264.50 | -58% | — |
| Sell at 2¢ | 3124 | 4% | -$7,966.26 | -88% | 47 sec |
| Sell at 3¢ | 2089 | 3% | -$7,963.79 | -88% | 49 sec |
| Sell at 5¢ | 1405 | 2% | -$7,837.25 | -86% | 63 sec |
| Sell at 10¢ | 849 | 1% | -$7,554.31 | -83% | 65 sec |
| Sell at 25¢ | 461 | 1% | -$6,972.59 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,318.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4039 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24536 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18624 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28112 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5018 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5005 | 17 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4999 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4993 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4991 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4984 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4958 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4954 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4953 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2617 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2603 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2551 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2319 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2272 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2211 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2190 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2169 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2157 | 11 | 3% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2102 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1755 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1643 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1280 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 152 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38314 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37010 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6286 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6919 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10850 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14178 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6607 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18697 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20845 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,290 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/7 12:44:51 AM | PALLADIUM | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:44:15 AM | NATGAS | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:43:28 AM | PLATINUM | DOWN | 1.5 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/7 12:43:10 AM | SILVER | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:43:10 AM | USDMXN | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:42:54 AM | ZEC | UP | 2.1 min | -0.678% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:42:54 AM | AUDUSD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:42:22 AM | ETH | UP | 2.6 min | -0.567% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:42:04 AM | DOGE | UP | 2.9 min | -0.578% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:41:48 AM | BTC | UP | 3.2 min | -0.766% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:41:48 AM | BNB | UP | 3.2 min | -0.545% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:41:48 AM | SOL | UP | 3.2 min | -0.555% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:41:32 AM | HYPE | UP | 3.5 min | -0.621% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:41:32 AM | XRP | UP | 3.5 min | -0.578% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:57 AM | PLATINUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:57 AM | SILVER | DOWN | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:57 AM | ZEC | UP | 2 sec | -0.012% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:41 AM | PALLADIUM | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:41 AM | USDCAD | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:41 AM | ETH | UP | 19 sec | -0.055% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:41 AM | BTC | DOWN | 19 sec | +0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:41 AM | XRP | UP | 19 sec | -0.138% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:41 AM | GOLD | DOWN | 19 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:41 AM | WTI | UP | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:41 AM | DOGE | DOWN | 19 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:41 AM | SOL | DOWN | 19 sec | +0.147% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:28:59 AM | NEAR | UP | 60 sec | -0.408% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:28:59 AM | BNB | UP | 60 sec | -0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:28:59 AM | AUDUSD | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:28:43 AM | HYPE | UP | 76 sec | -0.258% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
