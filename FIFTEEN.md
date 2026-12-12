# 15-Minute 1¢ Study

*Updated Sat Dec 12, 4:48 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5597 finished bets | 1% | $194.40 | +32% | +3.47¢ | $75.65 / $118.75 |

*Expect about **74 buys a day** (~$11.17/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5327 | $95.80 | +17% |
| Volatility model ≥ 2%, hold to the close | 10528 | -$43.25 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5597 | -$64.85 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78759 | 78689 | 284 (0%) | 1.07% | -$5,528.00 (-58%) | Hold to the close: -$5,528.00 (-58%) |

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
| Volatility model | 46218 | 4.5% | 0.4% (181) | -659% | ❌ Worse |
| Momentum model | 46218 | 4.4% | 0.4% (181) | -683% | ❌ Worse |
| Mean-reversion model | 46218 | 7.9% | 0.4% (181) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46218 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10528 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5597 | 57 | +32% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3228 | 35 | +63% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8752 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5327 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3458 | 31 | +31% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19000 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13227 | 100 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8735 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46430 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18717 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78689 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,528.00 | -58% | — |
| Sell at 2¢ | 3285 | 4% | -$8,313.90 | -87% | 47 sec |
| Sell at 3¢ | 2200 | 3% | -$8,310.00 | -87% | 49 sec |
| Sell at 5¢ | 1479 | 2% | -$8,178.65 | -86% | 63 sec |
| Sell at 10¢ | 891 | 1% | -$7,888.79 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,291.82 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,625.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4271 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25684 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19414 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29307 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5191 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5181 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5175 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5170 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5163 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5161 | 21 | 7% | 3% | -48% | -82% | -82% |
| XRP | 5131 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5129 | 20 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5129 | 25 | 5% | 2% | -33% | -86% | -88% |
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
| UP (bought YES) | 39942 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38747 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6416 | 25 | 2% | 1% | -27% | -80% | -79% |
| 0.05–0.1% | 7113 | 29 | 3% | 1% | -33% | -89% | -89% |
| 0.1–0.2% | 11179 | 39 | 4% | 2% | -53% | -89% | -88% |
| 0.2–0.5% | 14833 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6874 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19588 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18107 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19353 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,237 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/12 4:44:09 AM | NEAR | DOWN | 51 sec | +0.125% | 0¢ | ❌ Lost | $0.00 |
| 12/12 4:43:55 AM | ETH | DOWN | 65 sec | +0.042% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:43:55 AM | DOGE | UP | 65 sec | -0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:43:55 AM | XRP | DOWN | 65 sec | +0.077% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 4:43:22 AM | BTC | UP | 1.6 min | -0.109% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 4:43:06 AM | BNB | UP | 1.9 min | -0.195% | 0¢ | ❌ Lost | $0.00 |
| 12/12 4:41:04 AM | ZEC | DOWN | 3.9 min | +0.431% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:40:34 AM | SOL | DOWN | 4.4 min | +0.249% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:29:44 AM | HYPE | DOWN | 15 sec | -0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/12 4:29:28 AM | BNB | UP | 31 sec | -0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:29:28 AM | ZEC | DOWN | 31 sec | +0.014% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 4:29:28 AM | NEAR | DOWN | 31 sec | -0.070% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:28:58 AM | BTC | UP | 61 sec | -0.068% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:28:25 AM | XRP | UP | 1.6 min | -0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:28:25 AM | ETH | UP | 1.6 min | -0.072% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:26:51 AM | SOL | UP | 3.1 min | -0.232% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:25:02 AM | DOGE | UP | 5.0 min | -0.226% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:14:55 AM | XRP | DOWN | 4 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/12 4:14:09 AM | ETH | DOWN | 50 sec | +0.068% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:14:09 AM | BNB | DOWN | 50 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/12 4:13:37 AM | BTC | DOWN | 82 sec | +0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:13:21 AM | DOGE | DOWN | 1.6 min | +0.094% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:13:05 AM | ZEC | DOWN | 1.9 min | +0.201% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:12:39 AM | SOL | DOWN | 2.4 min | +0.175% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 4:12:03 AM | NEAR | DOWN | 3.0 min | +0.204% | 0¢ | ❌ Lost | -$0.15 |
| 12/12 4:11:33 AM | HYPE | DOWN | 3.5 min | +0.215% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 3:59:38 AM | NEAR | DOWN | 22 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/12 3:59:07 AM | ZEC | UP | 52 sec | -0.188% | 0¢ | ❌ Lost | $0.00 |
| 12/12 3:58:05 AM | HYPE | DOWN | 1.9 min | +0.094% | 1¢ | ❌ Lost | -$0.15 |
| 12/12 3:57:33 AM | ETH | DOWN | 2.5 min | +0.103% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
