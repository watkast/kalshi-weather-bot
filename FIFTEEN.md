# 15-Minute 1¢ Study

*Updated Sat Dec 26, 7:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6491 finished bets | 1% | $166.45 | +24% | +2.56¢ | $99.45 / $67.00 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6150 | $92.80 | +14% |
| Volatility model ≥ 2%, hold to the close | 12236 | -$63.75 | -4% |
| Momentum model ≥ 2%, hold to the close | 10109 | -$104.60 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92119 | 92030 | 346 (0%) | 1.07% | -$6,239.95 (-56%) | Hold to the close: -$6,239.95 (-56%) |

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
| Volatility model | 53780 | 4.5% | 0.4% (220) | -638% | ❌ Worse |
| Momentum model | 53780 | 4.4% | 0.4% (220) | -663% | ❌ Worse |
| Mean-reversion model | 53780 | 7.9% | 0.4% (220) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53780 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12236 | 99 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6491 | 62 | +24% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3756 | 39 | +55% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10109 | 74 | -9% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6150 | 53 | +14% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3999 | 35 | +28% | -68% | -69% | -65% |
| Mean-reversion model ≥ 2% | 22206 | 144 | -28% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15481 | 118 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10215 | 85 | -5% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54038 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92030 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,239.95 | -56% | — |
| Sell at 2¢ | 3935 | 4% | -$9,612.85 | -87% | 47 sec |
| Sell at 3¢ | 2628 | 3% | -$9,611.03 | -87% | 49 sec |
| Sell at 5¢ | 1744 | 2% | -$9,474.35 | -85% | 63 sec |
| Sell at 10¢ | 1036 | 1% | -$9,124.79 | -82% | 66 sec |
| Sell at 25¢ | 565 | 1% | -$8,415.80 | -76% | 80 sec |
| Sell at 50¢ | 360 | 0% | -$7,589.95 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5289 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30122 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22346 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34258 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6036 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6034 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6023 | 27 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6016 | 24 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6012 | 27 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 6008 | 19 | 5% | 2% | -59% | -86% | -86% |
| BTC | 5973 | 32 | 5% | 2% | -25% | -86% | -88% |
| XRP | 5973 | 21 | 4% | 2% | -55% | -88% | -88% |
| NEAR | 5963 | 23 | 5% | 2% | -48% | -86% | -87% |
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
| UP (bought YES) | 46500 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45530 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7215 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8126 | 33 | 3% | 1% | -31% | -90% | -89% |
| 0.1–0.2% | 13064 | 45 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17636 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7936 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23108 | 65 | 4% | 2% | -68% | -88% | -88% |
| Morning (6am–12pm) | 21539 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22264 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25119 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,503 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 7:44:33 AM | ZEC | UP | 26 sec | -0.017% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 7:44:17 AM | XRP | DOWN | 42 sec | +0.012% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 7:43:53 AM | HYPE | DOWN | 67 sec | +0.098% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 7:43:35 AM | SOL | DOWN | 85 sec | +0.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:42:55 AM | DOGE | DOWN | 2.1 min | +0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:42:43 AM | BTC | DOWN | 2.3 min | +0.151% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:42:43 AM | ETH | DOWN | 2.3 min | +0.126% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:42:08 AM | BNB | DOWN | 2.9 min | +0.056% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:29:07 AM | HYPE | UP | 53 sec | -0.094% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 7:29:07 AM | NEAR | DOWN | 53 sec | +0.144% | 0¢ | ❌ Lost | $0.00 |
| 12/26 7:29:07 AM | ZEC | UP | 53 sec | -0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/26 7:28:51 AM | DOGE | UP | 69 sec | -0.067% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 7:28:51 AM | ETH | UP | 69 sec | -0.075% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:28:46 AM | SOL | UP | 73 sec | -0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:28:22 AM | XRP | UP | 1.6 min | -0.149% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:27:52 AM | BTC | UP | 2.1 min | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:27:36 AM | BNB | UP | 2.4 min | -0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:14:53 AM | DOGE | DOWN | 6 sec | -0.020% | 0¢ | ❌ Lost | $0.00 |
| 12/26 7:14:39 AM | BNB | DOWN | 20 sec | -0.019% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 7:14:39 AM | HYPE | DOWN | 20 sec | +0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/26 7:14:23 AM | ETH | UP | 36 sec | -0.058% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 7:13:53 AM | ZEC | UP | 67 sec | -0.185% | 0¢ | ❌ Lost | $0.00 |
| 12/26 7:11:22 AM | NEAR | UP | 3.6 min | -0.409% | 3¢ | ❌ Lost | -$0.15 |
| 12/26 7:11:22 AM | XRP | UP | 3.6 min | -0.260% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 6:59:58 AM | NEAR | UP | 1 sec | -0.063% | 0¢ | ❌ Lost | $0.00 |
| 12/26 6:59:12 AM | SOL | DOWN | 47 sec | +0.059% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 6:59:04 AM | BNB | DOWN | 56 sec | +0.034% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 6:58:27 AM | DOGE | DOWN | 1.5 min | +0.122% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 6:58:13 AM | ETH | DOWN | 1.8 min | +0.119% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 6:57:57 AM | ZEC | DOWN | 2.0 min | +0.171% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
