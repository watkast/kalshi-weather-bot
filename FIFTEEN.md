# 15-Minute 1¢ Study

*Updated Wed Dec 30, 6:51 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6836 finished bets | 1% | $143.25 | +19% | +2.10¢ | $108.40 / $34.85 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6456 | $61.45 | +9% |
| Momentum model ≥ 2%, hold to the close | 10608 | -$118.85 | -10% |
| Volatility model ≥ 2%, hold to the close | 12889 | -$127.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97341 | 97250 | 367 (0%) | 1.07% | -$6,568.90 (-56%) | Hold to the close: -$6,568.90 (-56%) |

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
| Volatility model | 56718 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56718 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56718 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56718 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12889 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6836 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3956 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10608 | 77 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6456 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4192 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23447 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16383 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10806 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56977 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22982 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17291 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97250 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,568.90 | -56% | — |
| Sell at 2¢ | 4220 | 4% | -$10,161.70 | -87% | 47 sec |
| Sell at 3¢ | 2830 | 3% | -$10,141.20 | -87% | 49 sec |
| Sell at 5¢ | 1875 | 2% | -$9,970.15 | -85% | 63 sec |
| Sell at 10¢ | 1109 | 1% | -$9,568.11 | -82% | 66 sec |
| Sell at 25¢ | 600 | 1% | -$8,824.90 | -75% | 81 sec |
| Sell at 50¢ | 381 | 0% | -$7,945.15 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5776 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 32004 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23434 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36020 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6362 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6356 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6351 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6341 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6339 | 25 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 6335 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6303 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6299 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6291 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3341 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3277 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3215 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2945 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2875 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2850 | 10 | 3% | 2% | -67% | -95% | -95% |
| NATGAS | 2792 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2771 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2771 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2684 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2407 | 12 | 3% | 1% | -53% | -91% | -91% |
| USDCAD | 2263 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1957 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 601 | 2 | 2% | 1% | -69% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49182 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 48068 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7592 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8585 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13824 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18688 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8226 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26609 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,608 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 6:44:56 PM | SILVER | DOWN | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:44:56 PM | USDJPY | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:44:40 PM | GOLD | DOWN | 20 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:44:40 PM | PALLADIUM | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:44:40 PM | PLATINUM | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:44:40 PM | USDCAD | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:44:25 PM | BRENT | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:44:25 PM | WTI | UP | 34 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:43:47 PM | GBPUSD | UP | 73 sec | — | 11¢ | ❌ Lost | -$0.15 |
| 12/30 6:43:47 PM | USDMXN | DOWN | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:43:00 PM | AUDUSD | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:43:00 PM | NEAR | UP | 2.0 min | -0.848% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:41:55 PM | ZEC | UP | 3.1 min | -0.779% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:41:23 PM | NATGAS | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:41:07 PM | COPPER | DOWN | 3.9 min | — | 20¢ | ❌ Lost | -$0.15 |
| 12/30 6:40:09 PM | HYPE | UP | 4.8 min | -0.708% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:39:19 PM | BTC | UP | 5.7 min | -0.839% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:39:03 PM | SOL | UP | 6.0 min | -0.796% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:38:47 PM | DOGE | UP | 6.2 min | -0.812% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:36:53 PM | ETH | UP | 8.1 min | -0.831% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:36:37 PM | BNB | UP | 8.4 min | -0.751% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:36:37 PM | XRP | UP | 8.4 min | -0.902% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:29:50 PM | HYPE | DOWN | 10 sec | +0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:29:50 PM | PLATINUM | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:29:32 PM | BTC | DOWN | 27 sec | +0.049% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:29:32 PM | SOL | DOWN | 27 sec | +0.122% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:29:16 PM | BNB | DOWN | 43 sec | +0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:29:16 PM | DOGE | DOWN | 43 sec | +0.121% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:29:00 PM | EURUSD | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:27:54 PM | GBPUSD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
