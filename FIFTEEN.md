# 15-Minute 1¢ Study

*Updated Thu Dec 3, 3:36 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5306 finished bets | 1% | $208.90 | +36% | +3.94¢ | $90.80 / $118.10 |

*Expect about **80 buys a day** (~$12.03/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5020 | $98.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 9874 | $3.60 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5306 | -$49.85 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72646 | 72595 | 267 (0%) | 1.07% | -$5,040.60 (-57%) | Hold to the close: -$5,040.60 (-57%) |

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
| Volatility model | 42853 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42853 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42853 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42853 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9874 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5306 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3077 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8217 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5020 | 45 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3278 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17574 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12257 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8134 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43065 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17284 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12246 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72595 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,040.60 | -57% | — |
| Sell at 2¢ | 2983 | 4% | -$7,681.02 | -87% | 47 sec |
| Sell at 3¢ | 2012 | 3% | -$7,671.92 | -87% | 49 sec |
| Sell at 5¢ | 1359 | 2% | -$7,545.25 | -86% | 63 sec |
| Sell at 10¢ | 831 | 1% | -$7,255.99 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,697.03 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,064.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3820 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23530 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18018 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27214 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4823 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4804 | 16 | 5% | 2% | -57% | -89% | -88% |
| SOL | 4800 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4792 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4791 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4785 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4761 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4756 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4753 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2540 | 9 | 5% | 2% | -56% | -83% | -85% |
| WTI | 2532 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2488 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2256 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2215 | 7 | 2% | 1% | -71% | -91% | -91% |
| GBPUSD | 2150 | 8 | 3% | 1% | -65% | -96% | -95% |
| COPPER | 2133 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2115 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2087 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2042 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1696 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1581 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1206 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 587 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 550 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 539 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 533 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 119 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36897 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35698 | 128 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6223 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6829 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10679 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13591 | 59 | 7% | 3% | -50% | -86% | -85% |
| Over 0.5% | 5728 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17879 | 54 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,135 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/3 3:29:49 AM | NEAR | UP | 10 sec | +0.010% | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:29:33 AM | NATGAS | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:29:33 AM | ETH | UP | 26 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/3 3:29:33 AM | USDCAD | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:29:17 AM | BRENT | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:29:17 AM | USDJPY | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:29:02 AM | DOGE | UP | 57 sec | -0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 3:29:02 AM | XRP | UP | 57 sec | -0.292% | 0¢ | ❌ Lost | $0.00 |
| 12/3 3:28:46 AM | BNB | UP | 73 sec | -0.387% | 0¢ | ❌ Lost | $0.00 |
| 12/3 3:28:46 AM | SILVER | DOWN | 73 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:46 AM | WTI | UP | 73 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:46 AM | ZEC | UP | 73 sec | -0.472% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:46 AM | BTC | UP | 73 sec | -0.438% | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:46 AM | SOL | UP | 73 sec | -0.331% | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:30 AM | GBPUSD | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:14 AM | PLATINUM | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:28:14 AM | HYPE | DOWN | 1.8 min | +0.449% | 13¢ | ❌ Lost | -$0.15 |
| 12/3 3:25:13 AM | PALLADIUM | DOWN | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 3:14:50 AM | USDCAD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:14:34 AM | USDMXN | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:14:34 AM | WTI | DOWN | 26 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/3 3:14:34 AM | USDJPY | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:14:18 AM | GBPUSD | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:14:18 AM | BRENT | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:14:18 AM | NEAR | DOWN | 42 sec | +0.491% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 3:13:13 AM | DOGE | DOWN | 1.8 min | +0.739% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 3:13:13 AM | 5YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:13:13 AM | 2YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:13:13 AM | EURUSD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 3:12:56 AM | 10YRRATE | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
