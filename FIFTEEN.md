# 15-Minute 1¢ Study

*Updated Sun Dec 6, 11:36 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5420 finished bets | 1% | $210.60 | +36% | +3.89¢ | $84.35 / $126.25 |

*Expect about **77 buys a day** (~$11.62/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5167 | $95.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 10168 | -$4.85 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5420 | -$48.65 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75291 | 75240 | 274 (0%) | 1.07% | -$5,254.45 (-58%) | Hold to the close: -$5,254.45 (-58%) |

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
| Volatility model | 44601 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44601 | 4.4% | 0.4% (178) | -676% | ❌ Worse |
| Mean-reversion model | 44601 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44601 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10168 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5420 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3127 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8485 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5167 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3354 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18280 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12711 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8408 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44813 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17792 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12635 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75240 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,254.45 | -58% | — |
| Sell at 2¢ | 3121 | 4% | -$7,956.99 | -88% | 47 sec |
| Sell at 3¢ | 2087 | 3% | -$7,954.52 | -88% | 49 sec |
| Sell at 5¢ | 1404 | 2% | -$7,827.85 | -86% | 63 sec |
| Sell at 10¢ | 848 | 1% | -$7,545.57 | -83% | 65 sec |
| Sell at 25¢ | 460 | 1% | -$6,965.85 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,307.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4035 | 19 | 11% | 4% | -55% | -82% | -83% |
| 2–5 min | 24502 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18606 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28084 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5015 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5000 | 17 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4994 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4988 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4986 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4979 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4953 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4949 | 20 | 5% | 2% | -47% | -86% | -87% |
| XRP | 4949 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2613 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2601 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2548 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2315 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2270 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2208 | 8 | 2% | 1% | -66% | -96% | -95% |
| COPPER | 2188 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2167 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2153 | 11 | 3% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2098 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1751 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1640 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1276 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 151 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38274 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36966 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6283 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6916 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10845 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14164 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6590 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20812 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,288 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 11:29:50 PM | HYPE | DOWN | 10 sec | +0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:29:35 PM | BTC | UP | 24 sec | -0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:29:21 PM | SOL | DOWN | 38 sec | +0.144% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:29:05 PM | NEAR | DOWN | 54 sec | +0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:29:05 PM | ETH | UP | 54 sec | -0.136% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 11:28:33 PM | BRENT | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:28:33 PM | DOGE | DOWN | 86 sec | +0.320% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:28:18 PM | WTI | UP | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:28:18 PM | XRP | DOWN | 1.7 min | +0.292% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:28:02 PM | COPPER | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:27:46 PM | SILVER | UP | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:26:42 PM | BNB | UP | 3.3 min | -0.442% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:25:36 PM | ZEC | UP | 4.4 min | -1.051% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:25:36 PM | PLATINUM | UP | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:25:36 PM | GBPUSD | DOWN | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:25:20 PM | PALLADIUM | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:25:09 PM | EURUSD | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:24:01 PM | USDJPY | UP | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:14:54 PM | NATGAS | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:14:02 PM | ZEC | DOWN | 58 sec | +0.574% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:14:02 PM | HYPE | DOWN | 58 sec | +0.402% | 0¢ | ❌ Lost | $0.00 |
| 12/6 11:13:46 PM | NEAR | DOWN | 74 sec | +0.191% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:13:13 PM | ETH | DOWN | 1.8 min | +0.273% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:12:57 PM | GBPUSD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:12:05 PM | USDCAD | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:12:05 PM | USDMXN | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:11:49 PM | BNB | DOWN | 3.2 min | +0.461% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:11:33 PM | BTC | DOWN | 3.5 min | +0.654% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 11:11:33 PM | AUDUSD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 11:11:33 PM | SOL | DOWN | 3.5 min | +0.594% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
