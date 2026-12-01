# 15-Minute 1¢ Study

*Updated Tue Dec 1, 2:56 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5263 finished bets | 1% | $213.55 | +37% | +4.06¢ | $94.10 / $119.45 |

*Expect about **82 buys a day** (~$12.31/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4979 | $102.45 | +19% |
| Volatility model ≥ 2%, hold to the close | 9793 | $13.20 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5263 | -$45.20 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71911 | 71861 | 264 (0%) | 1.07% | -$4,990.65 (-57%) | Hold to the close: -$4,990.65 (-57%) |

*In play or awaiting result: 19. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 42536 | 4.6% | 0.4% (172) | -664% | ❌ Worse |
| Momentum model | 42536 | 4.5% | 0.4% (172) | -687% | ❌ Worse |
| Mean-reversion model | 42536 | 7.9% | 0.4% (172) | -805% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42536 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9793 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5263 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3052 | 34 | +66% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8148 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4979 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3253 | 30 | +34% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17444 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12159 | 96 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8066 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42748 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17065 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12048 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71861 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 264 | 0% | -$4,990.65 | -57% | — |
| Sell at 2¢ | 2953 | 4% | -$7,596.87 | -87% | 47 sec |
| Sell at 3¢ | 1990 | 3% | -$7,588.55 | -87% | 48 sec |
| Sell at 5¢ | 1343 | 2% | -$7,463.70 | -86% | 63 sec |
| Sell at 10¢ | 821 | 1% | -$7,177.14 | -83% | 65 sec |
| Sell at 25¢ | 445 | 1% | -$6,625.70 | -76% | 80 sec |
| Sell at 50¢ | 284 | 0% | -$5,999.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3772 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23286 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17838 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26952 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4787 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4770 | 16 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4765 | 20 | 5% | 2% | -45% | -86% | -86% |
| BNB | 4756 | 22 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 4755 | 14 | 5% | 2% | -62% | -86% | -86% |
| ETH | 4750 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4728 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4720 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4717 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2514 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2502 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2458 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2224 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2187 | 7 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2128 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2110 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2084 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2065 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2015 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1665 | 7 | 2% | 1% | -61% | -90% | -90% |
| USDCAD | 1555 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1177 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 573 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 538 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 531 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 522 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 104 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36551 | 137 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35310 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6181 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6788 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10605 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13482 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5677 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17240 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19914 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,169 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 2:56:38 AM | NEAR | UP | 3.4 min | -0.572% | — | In play | — |
| 12/1 2:56:20 AM | DOGE | UP | 3.6 min | -0.248% | — | In play | — |
| 12/1 2:56:04 AM | SOL | UP | 3.9 min | -0.288% | — | In play | — |
| 12/1 2:56:04 AM | BTC | UP | 3.9 min | -0.258% | — | In play | — |
| 12/1 2:56:04 AM | ETH | UP | 3.9 min | -0.312% | — | In play | — |
| 12/1 2:55:32 AM | PALLADIUM | UP | 4.5 min | — | — | In play | — |
| 12/1 2:55:12 AM | BNB | UP | 4.8 min | -0.334% | — | In play | — |
| 12/1 2:55:12 AM | XRP | UP | 4.8 min | -0.354% | — | In play | — |
| 12/1 2:55:12 AM | PLATINUM | UP | 4.8 min | — | — | In play | — |
| 12/1 2:54:56 AM | HYPE | UP | 5.1 min | -0.555% | — | In play | — |
| 12/1 2:54:56 AM | ZEC | UP | 5.1 min | -0.882% | — | In play | — |
| 12/1 2:54:25 AM | GOLD | UP | 5.6 min | — | — | In play | — |
| 12/1 2:53:35 AM | SILVER | UP | 6.4 min | — | — | In play | — |
| 12/1 2:44:52 AM | EURUSD | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:44:36 AM | WTI | DOWN | 24 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/1 2:44:36 AM | BRENT | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:44:36 AM | ZEC | DOWN | 24 sec | +0.023% | 0¢ | ❌ Lost | $0.00 |
| 12/1 2:44:36 AM | GOLD | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:44:00 AM | USDMXN | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:43:44 AM | NATGAS | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:43:44 AM | DOGE | DOWN | 76 sec | +0.074% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 2:43:29 AM | NEAR | DOWN | 1.5 min | +0.520% | 0¢ | ❌ Lost | $0.00 |
| 12/1 2:43:11 AM | PALLADIUM | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:43:11 AM | COPPER | UP | 1.8 min | — | 91¢ | ❌ Lost | -$0.15 |
| 12/1 2:43:11 AM | USDJPY | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:43:11 AM | PLATINUM | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 2:42:55 AM | AUDUSD | UP | 2.1 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/1 2:42:55 AM | SILVER | UP | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 2:41:46 AM | XRP | DOWN | 3.2 min | +0.251% | 5¢ | ❌ Lost | -$0.15 |
| 12/1 2:40:09 AM | ETH | DOWN | 4.8 min | +0.348% | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
