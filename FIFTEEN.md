# 15-Minute 1¢ Study

*Updated Wed Dec 30, 2:02 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6796 finished bets | 1% | $147.45 | +20% | +2.17¢ | $110.50 / $36.95 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6412 | $66.25 | +10% |
| Momentum model ≥ 2%, hold to the close | 10536 | -$110.60 | -9% |
| Volatility model ≥ 2%, hold to the close | 12797 | -$116.05 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96458 | 96369 | 364 (0%) | 1.07% | -$6,504.55 (-56%) | Hold to the close: -$6,504.55 (-56%) |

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
| Volatility model | 56305 | 4.5% | 0.4% (229) | -639% | ❌ Worse |
| Momentum model | 56305 | 4.4% | 0.4% (229) | -662% | ❌ Worse |
| Mean-reversion model | 56305 | 7.9% | 0.4% (229) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56305 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12797 | 100 | -8% | -77% | -77% | -74% |
| Volatility model ≥ 5% | 6796 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3939 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10536 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6412 | 53 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4169 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23268 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16255 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10727 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56564 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22731 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17074 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96369 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,504.55 | -56% | — |
| Sell at 2¢ | 4174 | 4% | -$10,067.31 | -87% | 47 sec |
| Sell at 3¢ | 2801 | 3% | -$10,046.16 | -87% | 49 sec |
| Sell at 5¢ | 1857 | 2% | -$9,889.50 | -85% | 63 sec |
| Sell at 10¢ | 1097 | 1% | -$9,491.48 | -82% | 66 sec |
| Sell at 25¢ | 593 | 1% | -$8,755.72 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,893.30 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5695 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31687 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23248 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35723 | 93 | 1% | 0% | -61% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6315 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6311 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6305 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6296 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6293 | 25 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 6289 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6257 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6252 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6246 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3307 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3241 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3182 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2911 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2847 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2822 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2764 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2744 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2744 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2656 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2377 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2238 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1926 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 827 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 796 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 787 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 708 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 580 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48701 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47668 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7560 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8537 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13752 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18510 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8143 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24125 | 70 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,610 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 1:59:54 AM | AUDUSD | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:54 AM | BRENT | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:54 AM | DOGE | DOWN | 5 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/30 1:59:54 AM | EURUSD | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:54 AM | USDCAD | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:54 AM | USDMXN | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:54 AM | WTI | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:09 AM | 2YRRATE | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:09 AM | COPPER | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:59:09 AM | GOLD | UP | 50 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 1:58:53 AM | USDJPY | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:58:37 AM | 10YRRATE | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:58:37 AM | 30YRRATE | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:58:37 AM | 5YRRATE | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:58:37 AM | BNB | DOWN | 83 sec | +0.056% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:57:59 AM | SILVER | UP | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:57:43 AM | HYPE | DOWN | 2.3 min | +0.220% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:57:43 AM | PALLADIUM | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:57:28 AM | BTC | DOWN | 2.5 min | +0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:57:28 AM | ETH | DOWN | 2.5 min | +0.191% | 0¢ | ❌ Lost | $0.00 |
| 12/30 1:57:28 AM | NATGAS | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:57:28 AM | SOL | DOWN | 2.5 min | +0.273% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:56:18 AM | NEAR | DOWN | 3.7 min | +0.569% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:54:59 AM | ZEC | DOWN | 5.0 min | +0.856% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:44:57 AM | GOLD | UP | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 1:44:18 AM | ZEC | DOWN | 41 sec | +0.127% | 0¢ | ❌ Lost | $0.00 |
| 12/30 1:44:02 AM | BTC | DOWN | 57 sec | +0.068% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 1:44:02 AM | ETH | DOWN | 57 sec | +0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/30 1:44:02 AM | PLATINUM | DOWN | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 1:43:46 AM | NEAR | UP | 73 sec | -0.373% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
