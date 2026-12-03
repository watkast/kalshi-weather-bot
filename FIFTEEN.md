# 15-Minute 1¢ Study

*Updated Thu Dec 3, 12:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5300 finished bets | 1% | $209.80 | +37% | +3.96¢ | $91.25 / $118.55 |

*Expect about **80 buys a day** (~$12.04/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5013 | $99.00 | +19% |
| Volatility model ≥ 2%, hold to the close | 9862 | $5.25 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5300 | -$48.95 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72586 | 72535 | 267 (0%) | 1.07% | -$5,032.95 (-57%) | Hold to the close: -$5,032.95 (-57%) |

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
| Volatility model | 42826 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42826 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42826 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42826 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9862 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5300 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3076 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8206 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5013 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3276 | 30 | +33% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17561 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12246 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8130 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43038 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17269 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12228 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72535 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,032.95 | -57% | — |
| Sell at 2¢ | 2978 | 4% | -$7,674.67 | -88% | 47 sec |
| Sell at 3¢ | 2008 | 3% | -$7,665.83 | -87% | 48 sec |
| Sell at 5¢ | 1356 | 2% | -$7,539.55 | -86% | 63 sec |
| Sell at 10¢ | 830 | 1% | -$7,249.65 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,689.38 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,056.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3814 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23515 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18003 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27190 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4820 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4801 | 16 | 4% | 2% | -57% | -89% | -88% |
| SOL | 4797 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4789 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4788 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4782 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4758 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4753 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4750 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2539 | 9 | 5% | 2% | -56% | -83% | -85% |
| WTI | 2530 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2486 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2253 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2213 | 7 | 2% | 1% | -70% | -91% | -91% |
| GBPUSD | 2148 | 8 | 3% | 1% | -65% | -96% | -95% |
| COPPER | 2132 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2112 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2084 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2041 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1695 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1578 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1204 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 585 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 549 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 538 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 532 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 117 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36879 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35656 | 128 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6221 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6829 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10675 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13580 | 59 | 7% | 3% | -50% | -86% | -85% |
| Over 0.5% | 5718 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17819 | 54 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,136 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/3 12:44:53 AM | EURUSD | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:44:53 AM | USDCAD | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:44:53 AM | DOGE | DOWN | 6 sec | +0.049% | 0¢ | ❌ Lost | $0.00 |
| 12/3 12:44:53 AM | COPPER | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:44:53 AM | PALLADIUM | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:44:37 AM | GBPUSD | DOWN | 22 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/3 12:44:37 AM | PLATINUM | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:44:37 AM | ETH | UP | 22 sec | -0.004% | 0¢ | ❌ Lost | $0.00 |
| 12/3 12:43:48 AM | GOLD | UP | 71 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/3 12:43:32 AM | SILVER | UP | 88 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/3 12:42:57 AM | XRP | DOWN | 2.0 min | +0.358% | 7¢ | ❌ Lost | -$0.15 |
| 12/3 12:42:41 AM | SOL | DOWN | 2.3 min | +0.544% | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:42:26 AM | USDMXN | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:41:38 AM | NEAR | DOWN | 3.4 min | +1.259% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:41:38 AM | WTI | UP | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:41:21 AM | BRENT | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:41:21 AM | HYPE | DOWN | 3.6 min | +0.967% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:41:05 AM | ZEC | DOWN | 3.9 min | +1.550% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:29:45 AM | PLATINUM | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:29:13 AM | PALLADIUM | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:29:13 AM | NATGAS | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:28:55 AM | EURUSD | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:28:08 AM | USDCAD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:28:08 AM | USDMXN | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:28:08 AM | GBPUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:27:19 AM | BRENT | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 12:26:30 AM | ETH | UP | 3.5 min | -0.713% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:26:14 AM | WTI | DOWN | 3.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:25:58 AM | NEAR | UP | 4.0 min | -1.571% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 12:25:58 AM | XRP | UP | 4.0 min | -0.578% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
