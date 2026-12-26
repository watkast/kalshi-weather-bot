# 15-Minute 1¢ Study

*Updated Sat Dec 26, 12:04 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6511 finished bets | 1% | $164.05 | +23% | +2.52¢ | $98.10 / $65.95 |

*Expect about **73 buys a day** (~$10.91/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6166 | $91.00 | +14% |
| Volatility model ≥ 2%, hold to the close | 12268 | -$67.80 | -5% |
| Momentum model ≥ 2%, hold to the close | 10130 | -$107.00 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92250 | 92161 | 346 (0%) | 1.07% | -$6,255.10 (-56%) | Hold to the close: -$6,255.10 (-56%) |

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
| Volatility model | 53911 | 4.5% | 0.4% (220) | -640% | ❌ Worse |
| Momentum model | 53911 | 4.4% | 0.4% (220) | -664% | ❌ Worse |
| Mean-reversion model | 53911 | 7.9% | 0.4% (220) | -782% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53911 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12268 | 99 | -5% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6511 | 62 | +23% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3770 | 39 | +55% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10130 | 74 | -9% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6166 | 53 | +14% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4008 | 35 | +28% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22261 | 144 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15525 | 118 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10242 | 85 | -5% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54169 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92161 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,255.10 | -56% | — |
| Sell at 2¢ | 3939 | 4% | -$9,626.96 | -87% | 47 sec |
| Sell at 3¢ | 2628 | 3% | -$9,626.18 | -87% | 49 sec |
| Sell at 5¢ | 1744 | 2% | -$9,489.50 | -85% | 63 sec |
| Sell at 10¢ | 1036 | 1% | -$9,139.94 | -82% | 66 sec |
| Sell at 25¢ | 565 | 1% | -$8,430.95 | -76% | 80 sec |
| Sell at 50¢ | 360 | 0% | -$7,605.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5304 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30158 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22387 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34297 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6051 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6049 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6038 | 27 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6028 | 24 | 5% | 2% | -48% | -87% | -87% |
| BNB | 6026 | 27 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 6023 | 19 | 5% | 2% | -59% | -86% | -86% |
| XRP | 5989 | 21 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5988 | 32 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 5977 | 23 | 5% | 2% | -48% | -86% | -87% |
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
| UP (bought YES) | 46562 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45599 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7242 | 27 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 8153 | 33 | 3% | 1% | -32% | -90% | -89% |
| 0.1–0.2% | 13105 | 45 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17668 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7940 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23108 | 65 | 4% | 2% | -68% | -88% | -88% |
| Morning (6am–12pm) | 21670 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22264 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25119 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,523 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 11:59:24 AM | HYPE | DOWN | 35 sec | +0.049% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 11:58:35 AM | BTC | UP | 84 sec | -0.096% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:58:35 AM | XRP | UP | 84 sec | -0.099% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:58:35 AM | ZEC | UP | 84 sec | -0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:57:46 AM | BNB | UP | 2.2 min | -0.120% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:57:14 AM | DOGE | UP | 2.8 min | -0.109% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:57:14 AM | NEAR | UP | 2.8 min | -0.229% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:56:58 AM | SOL | UP | 3.0 min | -0.169% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 11:56:23 AM | ETH | UP | 3.6 min | -0.138% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 11:28:04 AM | NEAR | DOWN | 1.9 min | +0.225% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:27:45 AM | XRP | DOWN | 2.2 min | +0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:27:15 AM | HYPE | UP | 2.7 min | -0.279% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:10:25 AM | NEAR | DOWN | 4.6 min | +0.722% | 3¢ | ❌ Lost | -$0.15 |
| 12/26 11:10:06 AM | DOGE | DOWN | 4.9 min | +0.434% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:09:50 AM | ZEC | DOWN | 5.2 min | +0.600% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:09:34 AM | HYPE | DOWN | 5.4 min | +0.385% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 11:09:18 AM | BTC | DOWN | 5.7 min | +0.435% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:09:18 AM | XRP | DOWN | 5.7 min | +0.286% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:08:00 AM | SOL | DOWN | 7.0 min | +0.369% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:07:30 AM | ETH | DOWN | 7.5 min | +0.505% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 11:06:15 AM | BNB | DOWN | 8.8 min | +0.405% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 10:59:59 AM | XRP | DOWN | 0 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/26 10:59:34 AM | ETH | UP | 25 sec | -0.008% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 10:59:18 AM | DOGE | UP | 41 sec | -0.071% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 10:59:18 AM | HYPE | UP | 41 sec | -0.050% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 10:59:02 AM | BNB | DOWN | 57 sec | +0.017% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 10:58:48 AM | BTC | UP | 72 sec | -0.069% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 10:57:30 AM | ZEC | DOWN | 2.5 min | +0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 10:44:16 AM | BTC | UP | 43 sec | -0.031% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 10:43:31 AM | ETH | UP | 88 sec | -0.075% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
