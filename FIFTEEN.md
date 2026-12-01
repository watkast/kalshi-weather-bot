# 15-Minute 1¢ Study

*Updated Tue Dec 1, 3:48 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5268 finished bets | 1% | $212.80 | +37% | +4.04¢ | $93.65 / $119.15 |

*Expect about **82 buys a day** (~$12.32/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4982 | $102.00 | +19% |
| Volatility model ≥ 2%, hold to the close | 9804 | $11.55 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5268 | -$45.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71979 | 71942 | 264 (0%) | 1.07% | -$5,001.00 (-58%) | Hold to the close: -$5,001.00 (-58%) |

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
| Volatility model | 42571 | 4.6% | 0.4% (172) | -663% | ❌ Worse |
| Momentum model | 42571 | 4.5% | 0.4% (172) | -686% | ❌ Worse |
| Mean-reversion model | 42571 | 7.9% | 0.4% (172) | -805% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42571 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9804 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5268 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3055 | 34 | +66% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8152 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4982 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3256 | 30 | +34% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17459 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12173 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8077 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42783 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17089 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12070 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71942 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 264 | 0% | -$5,001.00 | -58% | — |
| Sell at 2¢ | 2956 | 4% | -$7,606.44 | -87% | 47 sec |
| Sell at 3¢ | 1992 | 3% | -$7,598.12 | -87% | 49 sec |
| Sell at 5¢ | 1343 | 2% | -$7,474.05 | -86% | 63 sec |
| Sell at 10¢ | 821 | 1% | -$7,187.49 | -83% | 65 sec |
| Sell at 25¢ | 445 | 1% | -$6,636.05 | -76% | 80 sec |
| Sell at 50¢ | 284 | 0% | -$6,010.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3783 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23316 | 117 | 7% | 3% | -51% | -86% | -86% |
| 1–2 min | 17854 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26976 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4791 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4774 | 16 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4769 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4759 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4759 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4754 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4732 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4724 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4721 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2517 | 8 | 5% | 2% | -61% | -83% | -85% |
| WTI | 2505 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2461 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2228 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2189 | 7 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2132 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2112 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2088 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2067 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2019 | 4 | 1% | 1% | -82% | -93% | -93% |
| AUDUSD | 1668 | 7 | 2% | 1% | -61% | -90% | -90% |
| USDCAD | 1557 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1180 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 574 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 539 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 532 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 524 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 106 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36587 | 137 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35355 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6184 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6794 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10611 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13496 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5683 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17321 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19914 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,165 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 3:44:54 AM | 5YRRATE | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:44:54 AM | PALLADIUM | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:44:38 AM | NEAR | UP | 22 sec | -0.155% | 0¢ | ❌ Lost | $0.00 |
| 12/1 3:44:38 AM | HYPE | DOWN | 22 sec | +0.052% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:44:38 AM | USDMXN | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:43:45 AM | GOLD | UP | 74 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:43:45 AM | PLATINUM | UP | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:43:31 AM | SILVER | UP | 88 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:43:31 AM | USDJPY | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:42:41 AM | DOGE | DOWN | 2.3 min | +0.083% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:41:19 AM | GBPUSD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:41:04 AM | WTI | UP | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:41:04 AM | ETH | DOWN | 3.9 min | +0.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:41:04 AM | BRENT | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:40:48 AM | SOL | DOWN | 4.2 min | +0.313% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:40:48 AM | BNB | DOWN | 4.2 min | +0.236% | 2¢ | ❌ Lost | -$0.15 |
| 12/1 3:40:48 AM | BTC | DOWN | 4.2 min | +0.308% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:40:32 AM | XRP | DOWN | 4.5 min | +0.314% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:39:28 AM | USDCAD | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:39:28 AM | ZEC | DOWN | 5.5 min | +0.782% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:29:50 AM | NEAR | UP | 9 sec | -0.112% | 0¢ | ❌ Lost | $0.00 |
| 12/1 3:29:50 AM | PLATINUM | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:29:34 AM | AUDUSD | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:29:34 AM | ETH | UP | 25 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/1 3:29:34 AM | ZEC | UP | 25 sec | -0.226% | 0¢ | ❌ Lost | $0.00 |
| 12/1 3:29:20 AM | DOGE | UP | 40 sec | -0.086% | 0¢ | ❌ Lost | $0.00 |
| 12/1 3:29:20 AM | 10YRRATE | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 3:29:04 AM | XRP | UP | 56 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/1 3:28:48 AM | HYPE | DOWN | 72 sec | +0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 3:28:48 AM | BTC | DOWN | 72 sec | +0.087% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
