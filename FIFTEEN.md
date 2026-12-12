# 15-Minute 1¢ Study

*Updated Sat Dec 12, 7:47 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5609 finished bets | 1% | $192.90 | +32% | +3.44¢ | $75.05 / $117.85 |

*Expect about **74 buys a day** (~$11.17/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5335 | $95.05 | +17% |
| Volatility model ≥ 2%, hold to the close | 10546 | -$45.50 | -4% |
| Volatility model ≥ 5%, sell at 50¢ | 5609 | -$66.35 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78862 | 78792 | 284 (0%) | 1.07% | -$5,539.10 (-58%) | Hold to the close: -$5,539.10 (-58%) |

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
| Volatility model | 46321 | 4.5% | 0.4% (181) | -662% | ❌ Worse |
| Momentum model | 46321 | 4.4% | 0.4% (181) | -685% | ❌ Worse |
| Mean-reversion model | 46321 | 7.9% | 0.4% (181) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46321 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10546 | 86 | -4% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5609 | 57 | +32% | -71% | -71% | -67% |
| Volatility model ≥ 10% | 3236 | 35 | +63% | -63% | -61% | -57% |
| Momentum model ≥ 2% | 8767 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5335 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3465 | 31 | +31% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19034 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13250 | 100 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8753 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46533 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18717 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78792 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,539.10 | -58% | — |
| Sell at 2¢ | 3289 | 4% | -$8,323.96 | -87% | 47 sec |
| Sell at 3¢ | 2201 | 3% | -$8,320.71 | -87% | 49 sec |
| Sell at 5¢ | 1480 | 2% | -$8,189.10 | -86% | 63 sec |
| Sell at 10¢ | 891 | 1% | -$7,899.89 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,302.92 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,636.60 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4272 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25716 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19440 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29351 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5203 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5193 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5186 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5181 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5175 | 23 | 5% | 2% | -42% | -86% | -86% |
| ETH | 5172 | 21 | 7% | 3% | -48% | -82% | -82% |
| XRP | 5143 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5140 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5140 | 25 | 5% | 2% | -33% | -86% | -88% |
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
| UP (bought YES) | 39992 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38800 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6430 | 25 | 2% | 1% | -27% | -80% | -79% |
| 0.05–0.1% | 7136 | 29 | 3% | 1% | -33% | -89% | -89% |
| 0.1–0.2% | 11213 | 39 | 4% | 2% | -53% | -89% | -88% |
| 0.2–0.5% | 14863 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6876 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19632 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18166 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19353 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,249 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/12 7:44:42 AM | BNB | DOWN | 18 sec | -0.064% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 7:44:12 AM | BTC | UP | 48 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:44:12 AM | ETH | UP | 48 sec | -0.052% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 7:44:03 AM | SOL | UP | 57 sec | -0.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:44:03 AM | ZEC | UP | 57 sec | -0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:43:25 AM | XRP | DOWN | 1.6 min | +0.166% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:43:09 AM | DOGE | DOWN | 1.8 min | +0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:42:22 AM | HYPE | UP | 2.6 min | -0.277% | 2¢ | ❌ Lost | -$0.15 |
| 12/12 7:42:06 AM | NEAR | UP | 2.9 min | -0.448% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:29:43 AM | ZEC | UP | 17 sec | -0.121% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:29:27 AM | DOGE | DOWN | 33 sec | +0.117% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 7:29:11 AM | ETH | DOWN | 49 sec | +0.137% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:29:11 AM | HYPE | DOWN | 49 sec | +0.156% | 0¢ | ❌ Lost | $0.00 |
| 12/12 7:28:40 AM | BTC | DOWN | 79 sec | +0.195% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 7:28:40 AM | XRP | UP | 79 sec | -0.140% | 10¢ | ❌ Lost | -$0.15 |
| 12/12 7:28:24 AM | NEAR | DOWN | 1.6 min | +0.185% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:26:54 AM | BNB | DOWN | 3.1 min | +0.213% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 7:13:11 AM | NEAR | DOWN | 1.8 min | +0.198% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:12:08 AM | BTC | DOWN | 2.9 min | +0.273% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:12:08 AM | ZEC | DOWN | 2.9 min | +0.293% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:12:08 AM | XRP | DOWN | 2.9 min | +0.217% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:11:27 AM | BNB | DOWN | 3.5 min | +0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:10:50 AM | DOGE | DOWN | 4.2 min | +0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:10:34 AM | SOL | DOWN | 4.4 min | +0.465% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:10:19 AM | ETH | DOWN | 4.7 min | +0.279% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 7:10:19 AM | HYPE | DOWN | 4.7 min | +0.282% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:59:32 AM | XRP | DOWN | 27 sec | +0.038% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 6:59:32 AM | SOL | DOWN | 27 sec | +0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:59:02 AM | HYPE | UP | 57 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:58:51 AM | BTC | UP | 68 sec | -0.066% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
