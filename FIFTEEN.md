# 15-Minute 1¢ Study

*Updated Sun Dec 6, 11:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| Momentum model ≥ 5%, hold to the close | 5166 | $95.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 10166 | -$4.55 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5420 | -$48.65 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75253 | 75202 | 274 (0%) | 1.07% | -$5,249.65 (-58%) | Hold to the close: -$5,249.65 (-58%) |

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
| Volatility model | 44583 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44583 | 4.4% | 0.4% (178) | -676% | ❌ Worse |
| Mean-reversion model | 44583 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44583 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10166 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5420 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3127 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8484 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5166 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3354 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18275 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12708 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8406 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44795 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17780 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12627 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75202 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,249.65 | -58% | — |
| Sell at 2¢ | 3119 | 4% | -$7,952.71 | -88% | 47 sec |
| Sell at 3¢ | 2086 | 3% | -$7,950.11 | -88% | 49 sec |
| Sell at 5¢ | 1404 | 2% | -$7,823.05 | -86% | 63 sec |
| Sell at 10¢ | 848 | 1% | -$7,540.77 | -83% | 65 sec |
| Sell at 25¢ | 460 | 1% | -$6,961.05 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,303.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4030 | 19 | 11% | 4% | -55% | -81% | -83% |
| 2–5 min | 24484 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18599 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28076 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5013 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4998 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4992 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4986 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4984 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4977 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4951 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4947 | 20 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4947 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2612 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2600 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2546 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2313 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2268 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2206 | 8 | 2% | 1% | -66% | -96% | -95% |
| COPPER | 2186 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2166 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2152 | 11 | 3% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2096 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1750 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1639 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1275 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 150 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38260 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36942 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6282 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6915 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10841 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14157 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6585 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20774 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,289 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 10:59:56 PM | PLATINUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:59:22 PM | EURUSD | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:59:22 PM | NEAR | UP | 38 sec | -0.254% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:59:22 PM | SOL | UP | 38 sec | -0.154% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:59:22 PM | DOGE | DOWN | 38 sec | +0.099% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:59:22 PM | SILVER | DOWN | 38 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:59:06 PM | BNB | DOWN | 54 sec | +0.098% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:59:06 PM | PALLADIUM | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:58:50 PM | XRP | DOWN | 70 sec | +0.243% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:58:50 PM | ETH | DOWN | 70 sec | +0.157% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:57:11 PM | BTC | DOWN | 2.8 min | +0.403% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:56:55 PM | ZEC | UP | 3.1 min | -1.000% | 2¢ | ❌ Lost | -$0.15 |
| 12/6 10:56:23 PM | NATGAS | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:55:31 PM | HYPE | UP | 4.5 min | -0.852% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:44:50 PM | PALLADIUM | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:44:15 PM | SILVER | UP | 45 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:43:59 PM | ETH | UP | 61 sec | -0.318% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:43:08 PM | GOLD | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:42:52 PM | USDCAD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:42:36 PM | BTC | UP | 2.4 min | -0.378% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:42:20 PM | HYPE | UP | 2.7 min | -0.680% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:45 PM | GBPUSD | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:45 PM | XRP | UP | 3.2 min | -0.383% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:45 PM | NATGAS | UP | 3.2 min | — | 23¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:29 PM | NEAR | UP | 3.5 min | -0.838% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:29 PM | SOL | UP | 3.5 min | -0.509% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:41:13 PM | EURUSD | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:40:55 PM | DOGE | UP | 4.1 min | -0.590% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:40:06 PM | BNB | UP | 4.9 min | -0.558% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:39:00 PM | ZEC | UP | 6.0 min | -1.343% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
