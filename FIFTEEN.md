# 15-Minute 1¢ Study

*Updated Sat Dec 12, 7:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5612 finished bets | 1% | $192.45 | +32% | +3.43¢ | $74.75 / $117.70 |

*Expect about **74 buys a day** (~$11.10/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5337 | $94.75 | +17% |
| Volatility model ≥ 2%, hold to the close | 10551 | -$46.25 | -4% |
| Volatility model ≥ 5%, sell at 50¢ | 5612 | -$66.80 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78897 | 78827 | 284 (0%) | 1.07% | -$5,542.55 (-58%) | Hold to the close: -$5,542.55 (-58%) |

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
| Volatility model | 46356 | 4.5% | 0.4% (181) | -663% | ❌ Worse |
| Momentum model | 46356 | 4.4% | 0.4% (181) | -686% | ❌ Worse |
| Mean-reversion model | 46356 | 7.9% | 0.4% (181) | -810% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46356 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10551 | 86 | -4% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5612 | 57 | +32% | -71% | -71% | -67% |
| Volatility model ≥ 10% | 3238 | 35 | +63% | -63% | -61% | -58% |
| Momentum model ≥ 2% | 8769 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5337 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3467 | 31 | +31% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19047 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13259 | 100 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8758 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46568 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18717 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78827 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,542.55 | -58% | — |
| Sell at 2¢ | 3289 | 4% | -$8,327.41 | -87% | 47 sec |
| Sell at 3¢ | 2201 | 3% | -$8,324.16 | -87% | 49 sec |
| Sell at 5¢ | 1480 | 2% | -$8,192.55 | -86% | 63 sec |
| Sell at 10¢ | 891 | 1% | -$7,903.34 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,306.37 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,640.05 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4272 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25728 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19450 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29364 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5207 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5197 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5189 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5185 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5179 | 23 | 5% | 2% | -42% | -86% | -86% |
| ETH | 5176 | 21 | 7% | 3% | -48% | -82% | -82% |
| XRP | 5147 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5144 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5144 | 25 | 5% | 2% | -33% | -86% | -88% |
| WTI | 2738 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2726 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2676 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2432 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2384 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2339 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2290 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2280 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2265 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2203 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1876 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1763 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1387 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 637 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 630 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 608 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |
| USDMXN | 221 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40003 | 150 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 38824 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6435 | 25 | 2% | 1% | -27% | -80% | -79% |
| 0.05–0.1% | 7142 | 29 | 3% | 1% | -33% | -89% | -89% |
| 0.1–0.2% | 11225 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14874 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6877 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19632 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18175 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19353 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21667 | 57 | 4% | 2% | -70% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,254 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/12 7:44:37 PM | XRP | UP | 23 sec | -0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:44:37 PM | BNB | DOWN | 23 sec | -0.020% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:44:37 PM | ZEC | DOWN | 23 sec | +0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:44:20 PM | BTC | DOWN | 39 sec | +0.063% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:44:20 PM | ETH | DOWN | 39 sec | +0.058% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:44:20 PM | NEAR | DOWN | 39 sec | +0.132% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:44:20 PM | DOGE | DOWN | 39 sec | +0.062% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:44:20 PM | HYPE | DOWN | 39 sec | +0.158% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:43:55 PM | SOL | DOWN | 64 sec | +0.111% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:29:44 PM | BTC | DOWN | 16 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:29:11 PM | ZEC | DOWN | 48 sec | +0.113% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:28:05 PM | ETH | DOWN | 1.9 min | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:28:05 PM | DOGE | DOWN | 1.9 min | +0.150% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:28:05 PM | HYPE | DOWN | 1.9 min | +0.291% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:26:59 PM | SOL | DOWN | 3.0 min | +0.307% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:26:27 PM | NEAR | DOWN | 3.5 min | +0.357% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:25:51 PM | XRP | DOWN | 4.2 min | +0.179% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:25:19 PM | BNB | DOWN | 4.7 min | +0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:14:55 PM | ETH | DOWN | 5 sec | +0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:14:23 PM | BTC | DOWN | 37 sec | +0.049% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:14:23 PM | BNB | DOWN | 37 sec | -0.088% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:13:02 PM | DOGE | DOWN | 1.9 min | +0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:13:02 PM | ZEC | DOWN | 1.9 min | +0.327% | 1¢ | ❌ Lost | $0.00 |
| 12/12 7:12:38 PM | NEAR | DOWN | 2.4 min | +0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:11:31 PM | HYPE | DOWN | 3.5 min | +0.290% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:10:25 PM | XRP | UP | 4.6 min | -0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:58:52 AM | SOL | UP | 68 sec | -0.152% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:58:52 AM | ETH | UP | 68 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:58:36 AM | BTC | UP | 84 sec | -0.147% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:58:36 AM | DOGE | UP | 84 sec | -0.177% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
