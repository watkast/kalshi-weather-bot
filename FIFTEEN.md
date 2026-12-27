# 15-Minute 1¢ Study

*Updated Sun Dec 27, 2:02 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6634 finished bets | 1% | $150.25 | +21% | +2.26¢ | $105.05 / $45.20 |

*Expect about **73 buys a day** (~$10.99/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6269 | $79.90 | +12% |
| Volatility model ≥ 2%, hold to the close | 12467 | -$91.50 | -6% |
| Momentum model ≥ 2%, hold to the close | 10289 | -$125.45 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93080 | 92991 | 348 (0%) | 1.07% | -$6,315.15 (-56%) | Hold to the close: -$6,315.15 (-56%) |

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
| Volatility model | 54741 | 4.5% | 0.4% (222) | -644% | ❌ Worse |
| Momentum model | 54741 | 4.4% | 0.4% (222) | -668% | ❌ Worse |
| Mean-reversion model | 54741 | 7.9% | 0.4% (222) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54741 | 222 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12467 | 99 | -6% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6634 | 62 | +21% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3841 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10289 | 74 | -11% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6269 | 53 | +12% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4079 | 35 | +25% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22613 | 145 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15783 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10426 | 85 | -7% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54999 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92991 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,315.15 | -56% | — |
| Sell at 2¢ | 3989 | 4% | -$9,702.01 | -87% | 47 sec |
| Sell at 3¢ | 2672 | 3% | -$9,697.07 | -87% | 49 sec |
| Sell at 5¢ | 1768 | 2% | -$9,561.95 | -85% | 63 sec |
| Sell at 10¢ | 1048 | 1% | -$9,212.27 | -82% | 66 sec |
| Sell at 25¢ | 570 | 1% | -$8,488.45 | -76% | 80 sec |
| Sell at 50¢ | 363 | 0% | -$7,658.90 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5366 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30443 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22586 | 83 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34581 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6142 | 27 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 6140 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6130 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6121 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6116 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6116 | 24 | 5% | 2% | -48% | -87% | -87% |
| XRP | 6084 | 22 | 4% | 2% | -53% | -88% | -88% |
| BTC | 6077 | 33 | 5% | 2% | -24% | -86% | -87% |
| NEAR | 6073 | 23 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 46959 | 191 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46032 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7381 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8316 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13371 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 17891 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7979 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23265 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22532 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25324 | 73 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,649 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 1:58:18 PM | NEAR | UP | 1.7 min | -0.424% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:56:32 PM | ZEC | UP | 3.5 min | -0.886% | 0¢ | ❌ Lost | $0.00 |
| 12/27 1:56:19 PM | BTC | UP | 3.7 min | -0.326% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:56:19 PM | DOGE | UP | 3.7 min | -0.347% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:56:19 PM | SOL | UP | 3.7 min | -0.349% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:56:01 PM | BNB | UP | 4.0 min | -0.190% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:54:14 PM | ETH | UP | 5.8 min | -0.315% | 2¢ | ❌ Lost | -$0.15 |
| 12/27 1:53:14 PM | XRP | UP | 6.8 min | -0.386% | 2¢ | ❌ Lost | -$0.15 |
| 12/27 1:41:20 PM | ZEC | UP | 3.6 min | -0.477% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:41:04 PM | DOGE | UP | 3.9 min | -0.263% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:40:33 PM | BTC | UP | 4.4 min | -0.272% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:40:33 PM | SOL | UP | 4.4 min | -0.273% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:40:33 PM | XRP | UP | 4.4 min | -0.261% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:40:17 PM | BNB | UP | 4.7 min | -0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:40:17 PM | ETH | UP | 4.7 min | -0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:40:17 PM | NEAR | UP | 4.7 min | -0.465% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:39:14 PM | HYPE | UP | 5.8 min | -0.466% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:28:48 PM | NEAR | DOWN | 72 sec | +0.255% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:28:27 PM | HYPE | DOWN | 1.6 min | +0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:28:27 PM | SOL | DOWN | 1.6 min | +0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:28:13 PM | XRP | DOWN | 1.8 min | +0.112% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:27:41 PM | BNB | DOWN | 2.3 min | +0.091% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:27:41 PM | DOGE | DOWN | 2.3 min | +0.133% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:27:25 PM | ETH | DOWN | 2.6 min | +0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:27:11 PM | BTC | DOWN | 2.8 min | +0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:25:54 PM | ZEC | UP | 4.1 min | -0.609% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:14:07 PM | HYPE | UP | 53 sec | -0.117% | 0¢ | ❌ Lost | $0.00 |
| 12/27 1:11:38 PM | ZEC | UP | 3.4 min | -0.576% | 0¢ | ❌ Lost | $0.00 |
| 12/27 1:10:48 PM | BTC | UP | 4.2 min | -0.264% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 1:10:48 PM | NEAR | UP | 4.2 min | -0.357% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
