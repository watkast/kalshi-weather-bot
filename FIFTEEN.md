# 15-Minute 1¢ Study

*Updated Thu Dec 10, 5:52 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5557 finished bets | 1% | $198.15 | +33% | +3.57¢ | $77.75 / $120.40 |

*Expect about **76 buys a day** (~$11.38/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5289 | $99.25 | +18% |
| Volatility model ≥ 2%, hold to the close | 10455 | -$35.45 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5557 | -$61.10 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77874 | 77803 | 283 (0%) | 1.07% | -$5,437.75 (-58%) | Hold to the close: -$5,437.75 (-58%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 45752 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45752 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45752 | 7.9% | 0.4% (181) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45752 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10455 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5557 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3201 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8685 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5289 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3430 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18825 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13110 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8662 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45964 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18503 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13336 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77803 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,437.75 | -58% | — |
| Sell at 2¢ | 3256 | 4% | -$8,231.19 | -88% | 47 sec |
| Sell at 3¢ | 2181 | 3% | -$8,227.16 | -88% | 49 sec |
| Sell at 5¢ | 1467 | 2% | -$8,096.20 | -86% | 63 sec |
| Sell at 10¢ | 886 | 1% | -$7,805.09 | -83% | 65 sec |
| Sell at 25¢ | 477 | 1% | -$7,204.88 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,535.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4232 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25368 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19203 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28987 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5138 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5130 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5122 | 21 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 5119 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5113 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5109 | 21 | 7% | 3% | -48% | -82% | -82% |
| XRP | 5079 | 17 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5078 | 25 | 5% | 2% | -32% | -86% | -87% |
| NEAR | 5076 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2709 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2696 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2647 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2405 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2355 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2308 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2266 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2255 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2240 | 11 | 2% | 1% | -54% | -79% | -79% |
| PALLADIUM | 2177 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1847 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1735 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1363 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 632 | 2 | 3% | 1% | -70% | -79% | -79% |
| 30YRRATE | 615 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 596 | 3 | 4% | 2% | -53% | -94% | -95% |
| 2YRRATE | 576 | 4 | 3% | 2% | -35% | -62% | -61% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 205 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39476 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38327 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6370 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7045 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11061 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14635 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6838 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19487 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19058 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,223 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/10 5:44:46 AM | BRENT | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:44:46 AM | ZEC | DOWN | 14 sec | +0.013% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:44:31 AM | SILVER | UP | 28 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/10 5:44:14 AM | NEAR | UP | 45 sec | -0.221% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:43:42 AM | 10YRRATE | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:43:42 AM | USDMXN | UP | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:43:26 AM | 5YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:43:09 AM | 30YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:42:53 AM | XRP | DOWN | 2.1 min | +0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:42:21 AM | USDJPY | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:41:46 AM | BTC | DOWN | 3.2 min | +0.393% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:41:46 AM | ETH | DOWN | 3.2 min | +0.343% | 0¢ | ❌ Lost | $0.00 |
| 12/10 5:41:46 AM | DOGE | DOWN | 3.2 min | +0.324% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:41:30 AM | SOL | DOWN | 3.5 min | +0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:41:14 AM | BNB | DOWN | 3.8 min | +0.094% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:40:43 AM | GBPUSD | UP | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:40:11 AM | EURUSD | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:39:55 AM | GOLD | UP | 5.1 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/10 5:39:36 AM | HYPE | DOWN | 5.4 min | +0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:38:31 AM | USDCAD | UP | 6.5 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/10 5:29:51 AM | AUDUSD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:29:35 AM | ETH | UP | 25 sec | -0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/10 5:29:35 AM | SOL | DOWN | 25 sec | +0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:29:02 AM | DOGE | DOWN | 58 sec | +0.068% | 0¢ | ❌ Lost | $0.00 |
| 12/10 5:29:02 AM | HYPE | UP | 58 sec | -0.156% | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:29:02 AM | USDCAD | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:28:46 AM | BTC | UP | 74 sec | -0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:28:46 AM | NATGAS | DOWN | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/10 5:28:46 AM | XRP | UP | 74 sec | -0.112% | 1¢ | ❌ Lost | -$0.15 |
| 12/10 5:28:30 AM | PLATINUM | DOWN | 1.5 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
