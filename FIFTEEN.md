# 15-Minute 1¢ Study

*Updated Mon Dec 7, 11:16 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5445 finished bets | 1% | $208.65 | +35% | +3.83¢ | $83.00 / $125.65 |

*Expect about **77 buys a day** (~$11.51/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5189 | $93.95 | +17% |
| Volatility model ≥ 2%, hold to the close | 10237 | -$12.65 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5445 | -$50.60 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76027 | 75976 | 274 (0%) | 1.07% | -$5,344.75 (-58%) | Hold to the close: -$5,344.75 (-58%) |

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
| Volatility model | 44920 | 4.5% | 0.4% (178) | -656% | ❌ Worse |
| Momentum model | 44920 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 44920 | 7.9% | 0.4% (178) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44920 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10237 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5445 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3141 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8526 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5189 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3369 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18430 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12813 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8468 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45132 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18003 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12841 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75976 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,344.75 | -58% | — |
| Sell at 2¢ | 3154 | 4% | -$8,038.71 | -88% | 47 sec |
| Sell at 3¢ | 2108 | 3% | -$8,036.63 | -88% | 49 sec |
| Sell at 5¢ | 1416 | 2% | -$7,910.35 | -86% | 63 sec |
| Sell at 10¢ | 857 | 1% | -$7,624.08 | -83% | 65 sec |
| Sell at 25¢ | 464 | 1% | -$7,042.91 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,391.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4096 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24749 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18793 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28325 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5048 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5037 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5030 | 20 | 4% | 2% | -48% | -87% | -86% |
| DOGE | 5024 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5022 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5013 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4987 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4987 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4984 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2642 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2629 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2577 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2341 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2296 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2240 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2211 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2194 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2180 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2123 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1781 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1669 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1300 | 2 | 2% | 1% | -86% | -97% | -97% |
| 10YRRATE | 613 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 580 | 0 | 3% | 1% | -100% | -96% | -94% |
| 2YRRATE | 559 | 4 | 4% | 2% | -33% | -60% | -60% |
| 5YRRATE | 559 | 2 | 3% | 2% | -67% | -94% | -95% |
| INX | 192 | 1 | 3% | 1% | -51% | -95% | -96% |
| USDMXN | 158 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38614 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37362 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6302 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6939 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10889 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14296 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6691 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18787 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17848 | 82 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18405 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20936 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,262 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/7 11:14:44 PM | ETH | UP | 16 sec | -0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:14:44 PM | COPPER | DOWN | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:14:44 PM | DOGE | DOWN | 16 sec | +0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:14:22 PM | HYPE | UP | 37 sec | -0.127% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:14:22 PM | BTC | UP | 37 sec | -0.059% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:14:06 PM | GOLD | DOWN | 53 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:14:06 PM | XRP | UP | 53 sec | -0.164% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:14:06 PM | ZEC | UP | 53 sec | -0.179% | 0¢ | ❌ Lost | $0.00 |
| 12/7 11:13:50 PM | SOL | UP | 69 sec | -0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:13:50 PM | NATGAS | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:12:45 PM | AUDUSD | DOWN | 2.2 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/7 11:12:29 PM | USDCAD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:11:03 PM | GBPUSD | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:11:03 PM | BNB | UP | 3.9 min | -0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 11:09:23 PM | EURUSD | DOWN | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 11:08:31 PM | USDJPY | UP | 6.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 10:59:47 PM | NEAR | UP | 12 sec | -0.101% | 0¢ | ❌ Lost | $0.00 |
| 12/7 10:59:47 PM | ZEC | UP | 12 sec | -0.117% | 0¢ | ❌ Lost | $0.00 |
| 12/7 10:59:29 PM | USDCAD | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 10:59:13 PM | SOL | DOWN | 46 sec | +0.093% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 10:58:57 PM | GBPUSD | UP | 62 sec | — | 3¢ | ❌ Lost | -$0.15 |
| 12/7 10:58:57 PM | EURUSD | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 10:58:22 PM | NATGAS | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 10:57:50 PM | USDJPY | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 10:57:34 PM | ETH | DOWN | 2.4 min | +0.213% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 10:56:41 PM | PLATINUM | DOWN | 3.3 min | — | 41¢ | ❌ Lost | -$0.15 |
| 12/7 10:56:41 PM | BTC | DOWN | 3.3 min | +0.453% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 10:56:25 PM | AUDUSD | DOWN | 3.6 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/7 10:56:10 PM | HYPE | DOWN | 3.8 min | +0.387% | 3¢ | ❌ Lost | -$0.15 |
| 12/7 10:54:57 PM | PALLADIUM | DOWN | 5.0 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
