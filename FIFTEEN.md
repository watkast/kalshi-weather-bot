# 15-Minute 1¢ Study

*Updated Sat Dec 12, 6:33 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5605 finished bets | 1% | $193.50 | +32% | +3.45¢ | $75.20 / $118.30 |

*Expect about **74 buys a day** (~$11.17/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5332 | $95.35 | +17% |
| Volatility model ≥ 2%, hold to the close | 10538 | -$44.45 | -4% |
| Volatility model ≥ 5%, sell at 50¢ | 5605 | -$65.75 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78821 | 78751 | 284 (0%) | 1.07% | -$5,534.75 (-58%) | Hold to the close: -$5,534.75 (-58%) |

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
| Volatility model | 46280 | 4.5% | 0.4% (181) | -661% | ❌ Worse |
| Momentum model | 46280 | 4.4% | 0.4% (181) | -684% | ❌ Worse |
| Mean-reversion model | 46280 | 7.9% | 0.4% (181) | -808% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46280 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10538 | 86 | -4% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5605 | 57 | +32% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3234 | 35 | +63% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8761 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5332 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3463 | 31 | +31% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19022 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13243 | 100 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8747 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46492 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18717 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78751 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,534.75 | -58% | — |
| Sell at 2¢ | 3287 | 4% | -$8,320.13 | -87% | 47 sec |
| Sell at 3¢ | 2200 | 3% | -$8,316.75 | -87% | 49 sec |
| Sell at 5¢ | 1479 | 2% | -$8,185.40 | -86% | 63 sec |
| Sell at 10¢ | 891 | 1% | -$7,895.54 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,298.57 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,632.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4272 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25703 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19428 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29335 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5198 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5188 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5182 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5177 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5170 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5168 | 21 | 7% | 3% | -48% | -82% | -82% |
| XRP | 5138 | 17 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5136 | 25 | 5% | 2% | -33% | -86% | -88% |
| NEAR | 5135 | 20 | 5% | 2% | -48% | -86% | -87% |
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
| UP (bought YES) | 39974 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38777 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6426 | 25 | 2% | 1% | -27% | -80% | -79% |
| 0.05–0.1% | 7129 | 29 | 3% | 1% | -33% | -89% | -89% |
| 0.1–0.2% | 11198 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14849 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6875 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19632 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18125 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19353 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,243 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/12 6:29:38 AM | NEAR | DOWN | 22 sec | -0.004% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 6:29:24 AM | HYPE | DOWN | 36 sec | +0.054% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:29:08 AM | BNB | DOWN | 52 sec | +0.053% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:28:53 AM | ZEC | DOWN | 66 sec | +0.203% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:28:53 AM | XRP | DOWN | 66 sec | +0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:28:23 AM | ETH | DOWN | 1.6 min | +0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:28:23 AM | SOL | DOWN | 1.6 min | +0.158% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:27:37 AM | BTC | DOWN | 2.4 min | +0.221% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:27:21 AM | DOGE | DOWN | 2.6 min | +0.178% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:14:45 AM | ETH | UP | 15 sec | -0.003% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:14:29 AM | DOGE | UP | 31 sec | -0.065% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:14:29 AM | ZEC | UP | 31 sec | -0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:14:29 AM | XRP | UP | 31 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:14:15 AM | BNB | UP | 45 sec | -0.104% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:14:15 AM | SOL | UP | 45 sec | -0.078% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 6:14:04 AM | BTC | UP | 55 sec | -0.077% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 6:13:13 AM | HYPE | UP | 1.8 min | -0.198% | 0¢ | ❌ Lost | $0.00 |
| 12/12 6:11:23 AM | NEAR | UP | 3.6 min | -0.498% | 2¢ | ❌ Lost | -$0.15 |
| 12/12 5:59:04 AM | HYPE | DOWN | 56 sec | +0.178% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 5:58:55 AM | DOGE | DOWN | 64 sec | +0.067% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 5:58:55 AM | NEAR | DOWN | 64 sec | +0.067% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:57:47 AM | SOL | DOWN | 2.2 min | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:57:01 AM | ZEC | DOWN | 3.0 min | +0.403% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:56:45 AM | BTC | DOWN | 3.2 min | +0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:55:45 AM | ETH | DOWN | 4.2 min | +0.248% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:55:30 AM | BNB | DOWN | 4.5 min | +0.113% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:55:14 AM | XRP | DOWN | 4.8 min | +0.256% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:44:11 AM | HYPE | DOWN | 48 sec | +0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:43:55 AM | DOGE | UP | 64 sec | -0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 5:43:23 AM | BTC | UP | 1.6 min | -0.131% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
