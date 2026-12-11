# 15-Minute 1¢ Study

*Updated Fri Dec 11, 12:20 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5569 finished bets | 1% | $196.95 | +33% | +3.54¢ | $77.00 / $119.95 |

*Expect about **75 buys a day** (~$11.21/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5306 | $97.15 | +17% |
| Volatility model ≥ 2%, hold to the close | 10487 | -$39.20 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5569 | -$62.30 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78407 | 78337 | 283 (0%) | 1.07% | -$5,503.15 (-58%) | Hold to the close: -$5,503.15 (-58%) |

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
| Volatility model | 45992 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 45992 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45992 | 7.9% | 0.4% (181) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45992 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10487 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5569 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3208 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8717 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5306 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3442 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18902 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13157 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8689 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46204 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18659 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13474 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78337 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,503.15 | -58% | — |
| Sell at 2¢ | 3269 | 4% | -$8,293.21 | -88% | 47 sec |
| Sell at 3¢ | 2189 | 3% | -$8,289.44 | -88% | 49 sec |
| Sell at 5¢ | 1470 | 2% | -$8,159.65 | -86% | 63 sec |
| Sell at 10¢ | 887 | 1% | -$7,869.18 | -83% | 65 sec |
| Sell at 25¢ | 477 | 1% | -$7,270.28 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,600.65 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4253 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25561 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19329 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29181 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5166 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5156 | 17 | 5% | 2% | -57% | -89% | -87% |
| SOL | 5150 | 21 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5144 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5139 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5136 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5105 | 25 | 5% | 2% | -32% | -86% | -88% |
| XRP | 5105 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5103 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2729 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2717 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2667 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2423 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2375 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2331 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2285 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2276 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2261 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2195 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1869 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1757 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1382 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 635 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 620 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 601 | 3 | 3% | 2% | -53% | -94% | -95% |
| 2YRRATE | 579 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 217 | 1 | 3% | 1% | -57% | -94% | -96% |
| USDMXN | 214 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39780 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38557 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6389 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7071 | 29 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 11113 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14755 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6861 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18107 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19079 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,222 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/11 12:14:31 PM | AUDUSD | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | SOL | UP | 28 sec | -0.038% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | NEAR | DOWN | 28 sec | -0.043% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | NATGAS | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:15 PM | ZEC | UP | 45 sec | -0.248% | 0¢ | ❌ Lost | $0.00 |
| 12/11 12:14:15 PM | 10YRRATE | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:15 PM | HYPE | UP | 45 sec | -0.197% | 0¢ | ❌ Lost | $0.00 |
| 12/11 12:14:15 PM | SILVER | UP | 45 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:13:56 PM | BNB | DOWN | 64 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/11 12:13:56 PM | BTC | DOWN | 64 sec | +0.129% | 0¢ | ❌ Lost | $0.00 |
| 12/11 12:13:40 PM | COPPER | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:13:40 PM | GOLD | UP | 80 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:13:40 PM | USDJPY | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:13:24 PM | ETH | DOWN | 1.6 min | +0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:12:52 PM | XRP | DOWN | 2.1 min | +0.247% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:12:36 PM | WTI | UP | 2.4 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/11 12:11:45 PM | PALLADIUM | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:11:29 PM | 30YRRATE | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:11:13 PM | 5YRRATE | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:11:13 PM | BRENT | UP | 3.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:10:15 PM | INX | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:48 AM | EURUSD | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:29 AM | USDCAD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:29 AM | BTC | UP | 31 sec | -0.040% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:29 AM | USDJPY | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:29 AM | DOGE | DOWN | 31 sec | +0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/11 11:59:29 AM | 2YRRATE | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:29 AM | NATGAS | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:13 AM | 30YRRATE | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 11:59:13 AM | ETH | UP | 47 sec | -0.068% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
