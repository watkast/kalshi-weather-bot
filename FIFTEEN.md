# 15-Minute 1¢ Study

*Updated Mon Dec 28, 12:56 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6710 finished bets | 1% | $141.70 | +20% | +2.11¢ | $115.45 / $26.25 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6335 | $73.30 | +11% |
| Volatility model ≥ 2%, hold to the close | 12609 | -$108.15 | -7% |
| Momentum model ≥ 2%, hold to the close | 10398 | -$109.45 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94356 | 94267 | 354 (0%) | 1.07% | -$6,389.25 (-56%) | Hold to the close: -$6,389.25 (-56%) |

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
| Volatility model | 55354 | 4.5% | 0.4% (225) | -640% | ❌ Worse |
| Momentum model | 55354 | 4.4% | 0.4% (225) | -664% | ❌ Worse |
| Mean-reversion model | 55354 | 7.9% | 0.4% (225) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55354 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12609 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6710 | 62 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3882 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10398 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6335 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4118 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22877 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15970 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10551 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55613 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22112 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94267 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,389.25 | -56% | — |
| Sell at 2¢ | 4064 | 4% | -$9,840.61 | -87% | 47 sec |
| Sell at 3¢ | 2728 | 3% | -$9,833.33 | -87% | 49 sec |
| Sell at 5¢ | 1806 | 2% | -$9,695.35 | -85% | 63 sec |
| Sell at 10¢ | 1068 | 1% | -$9,344.17 | -82% | 66 sec |
| Sell at 25¢ | 580 | 1% | -$8,613.45 | -76% | 80 sec |
| Sell at 50¢ | 369 | 0% | -$7,762.50 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5470 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30973 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22832 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34977 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6209 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6206 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6198 | 27 | 7% | 3% | -44% | -82% | -82% |
| SOL | 6187 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6187 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6185 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6154 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6147 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6140 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3232 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3164 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3097 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2822 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2775 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2750 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2687 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2679 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2668 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2580 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2296 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2157 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1851 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 800 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 779 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 763 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 691 | 4 | 3% | 1% | -46% | -67% | -67% |
| USDMXN | 528 | 1 | 2% | 1% | -82% | -80% | -79% |
| INX | 335 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47628 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46639 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7447 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8410 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13507 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18146 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8041 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22798 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,649 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 12:44:48 PM | BRENT | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:48 PM | USDCAD | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:32 PM | BTC | DOWN | 27 sec | +0.029% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:32 PM | USDMXN | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:16 PM | BNB | DOWN | 43 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:44:16 PM | HYPE | DOWN | 43 sec | +0.069% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:16 PM | XRP | UP | 43 sec | -0.118% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:16 PM | ZEC | UP | 43 sec | -0.075% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:00 PM | AUDUSD | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:00 PM | DOGE | UP | 60 sec | -0.162% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:00 PM | USDJPY | UP | 60 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/28 12:44:00 PM | WTI | DOWN | 60 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:43:19 PM | COPPER | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:43:19 PM | GBPUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:42:47 PM | ETH | DOWN | 2.2 min | +0.164% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:42:47 PM | PALLADIUM | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:42:47 PM | SOL | DOWN | 2.2 min | +0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:42:18 PM | PLATINUM | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:42:02 PM | NEAR | UP | 3.0 min | -0.319% | 4¢ | ❌ Lost | -$0.15 |
| 12/28 12:41:46 PM | NATGAS | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:41:30 PM | SILVER | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:59 PM | DOGE | UP | 1 sec | -0.015% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:59 PM | NATGAS | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:59 PM | PALLADIUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:44 PM | GOLD | UP | 15 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:29:44 PM | NEAR | DOWN | 15 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:29:44 PM | SILVER | UP | 15 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:29:19 PM | AUDUSD | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:19 PM | GBPUSD | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:29:03 PM | XRP | DOWN | 56 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
