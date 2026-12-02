# 15-Minute 1¢ Study

*Updated Wed Dec 2, 2:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5294 finished bets | 1% | $210.25 | +37% | +3.97¢ | $91.70 / $118.55 |

*Expect about **81 buys a day** (~$12.20/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5009 | $99.30 | +19% |
| Volatility model ≥ 2%, hold to the close | 9851 | $6.15 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5294 | -$48.50 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72366 | 72329 | 267 (0%) | 1.07% | -$5,008.20 (-57%) | Hold to the close: -$5,008.20 (-57%) |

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
| Volatility model | 42732 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42732 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42732 | 8.0% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42732 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9851 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5294 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3071 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8196 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5009 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3274 | 30 | +33% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17523 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12225 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8115 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42944 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17214 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12171 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72329 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,008.20 | -57% | — |
| Sell at 2¢ | 2974 | 4% | -$7,650.96 | -87% | 47 sec |
| Sell at 3¢ | 2005 | 3% | -$7,642.25 | -87% | 49 sec |
| Sell at 5¢ | 1354 | 2% | -$7,516.10 | -86% | 63 sec |
| Sell at 10¢ | 830 | 1% | -$7,224.90 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,664.63 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,031.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3808 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23442 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17950 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27116 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4809 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4792 | 16 | 4% | 2% | -57% | -89% | -88% |
| SOL | 4786 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4778 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4778 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4771 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4748 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4743 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4739 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2533 | 9 | 5% | 2% | -56% | -83% | -84% |
| WTI | 2521 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2479 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2245 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2204 | 7 | 2% | 1% | -70% | -91% | -91% |
| GBPUSD | 2141 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2126 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2105 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2080 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2035 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1686 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1572 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1195 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 579 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 545 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 536 | 4 | 4% | 2% | -30% | -59% | -58% |
| 5YRRATE | 529 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 113 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36760 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35569 | 128 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6206 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6817 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10656 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13553 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5697 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17613 | 54 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,150 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/2 1:59:55 AM | USDCAD | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:55 AM | COPPER | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:39 AM | PLATINUM | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:39 AM | HYPE | UP | 21 sec | +0.004% | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:59:39 AM | NATGAS | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:20 AM | AUDUSD | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:04 AM | GBPUSD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:04 AM | 30YRRATE | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:04 AM | ZEC | UP | 55 sec | -0.315% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:59:04 AM | WTI | DOWN | 55 sec | — | 13¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:48 AM | XRP | UP | 71 sec | -0.169% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:48 AM | EURUSD | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:32 AM | GOLD | DOWN | 88 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:32 AM | DOGE | UP | 88 sec | -0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:58:32 AM | USDJPY | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:17 AM | BRENT | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:17 AM | SOL | UP | 1.7 min | -0.172% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:58:01 AM | NEAR | UP | 2.0 min | -0.324% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:56:42 AM | SILVER | DOWN | 3.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:56:10 AM | BTC | UP | 3.8 min | -0.255% | 2¢ | ❌ Lost | -$0.15 |
| 12/2 1:56:10 AM | BNB | UP | 3.8 min | -0.288% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:54:51 AM | ETH | UP | 5.2 min | -0.384% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:44:38 AM | EURUSD | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:44:20 AM | BRENT | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:44:04 AM | NATGAS | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:43:48 AM | ZEC | UP | 71 sec | -0.313% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:43:48 AM | ETH | UP | 71 sec | -0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:43:32 AM | USDJPY | DOWN | 88 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:43:32 AM | USDMXN | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:43:32 AM | GOLD | UP | 88 sec | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
