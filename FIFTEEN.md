# 15-Minute 1¢ Study

*Updated Tue Dec 8, 9:20 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5481 finished bets | 1% | $205.50 | +35% | +3.75¢ | $80.75 / $124.75 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5233 | $103.75 | +19% |
| Volatility model ≥ 2%, hold to the close | 10321 | -$21.05 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5481 | -$53.75 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76781 | 76730 | 277 (0%) | 1.07% | -$5,391.85 (-58%) | Hold to the close: -$5,391.85 (-58%) |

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
| Volatility model | 45282 | 4.5% | 0.4% (181) | -652% | ❌ Worse |
| Momentum model | 45282 | 4.4% | 0.4% (181) | -676% | ❌ Worse |
| Mean-reversion model | 45282 | 7.9% | 0.4% (181) | -796% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45282 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10321 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5481 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3165 | 35 | +66% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8588 | 65 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5233 | 47 | +19% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3398 | 31 | +33% | -65% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18599 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12935 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8546 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45494 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18196 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13040 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76730 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,391.85 | -58% | — |
| Sell at 2¢ | 3196 | 4% | -$8,116.89 | -88% | 47 sec |
| Sell at 3¢ | 2143 | 3% | -$8,112.08 | -88% | 49 sec |
| Sell at 5¢ | 1437 | 2% | -$7,985.80 | -86% | 63 sec |
| Sell at 10¢ | 866 | 1% | -$7,701.39 | -83% | 65 sec |
| Sell at 25¢ | 468 | 1% | -$7,118.77 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,460.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4140 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 24979 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18966 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28632 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5089 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5077 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5070 | 21 | 4% | 2% | -46% | -87% | -86% |
| DOGE | 5066 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5061 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5055 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5027 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5025 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5024 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2670 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2658 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2603 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2366 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2322 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2269 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2233 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2218 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2207 | 11 | 2% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2137 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1811 | 7 | 2% | 1% | -64% | -91% | -91% |
| USDCAD | 1697 | 1 | 2% | 1% | -95% | -96% | -96% |
| BRENT | 1322 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 596 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 573 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 174 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38980 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37750 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6326 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6985 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10961 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14456 | 62 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6751 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18729 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 21024 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,252 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 9:14:53 PM | BRENT | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:14:53 PM | ETH | UP | 7 sec | -0.074% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:14:35 PM | PLATINUM | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:14:19 PM | AUDUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:14:19 PM | WTI | UP | 41 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:14:19 PM | GBPUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:14:19 PM | EURUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:14:03 PM | SOL | DOWN | 57 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:13:46 PM | NATGAS | DOWN | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:13:46 PM | SILVER | DOWN | 73 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:12:40 PM | DOGE | DOWN | 2.3 min | +0.266% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:12:40 PM | BNB | DOWN | 2.3 min | +0.191% | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:12:40 PM | USDJPY | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:12:40 PM | BTC | DOWN | 2.3 min | +0.213% | 6¢ | ❌ Lost | -$0.15 |
| 12/8 9:12:20 PM | NEAR | DOWN | 2.7 min | +0.422% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:12:20 PM | HYPE | DOWN | 2.7 min | +0.251% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:12:04 PM | ZEC | DOWN | 2.9 min | +0.522% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:11:33 PM | GOLD | DOWN | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:11:33 PM | XRP | DOWN | 3.4 min | +0.267% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:10:27 PM | USDCAD | DOWN | 4.5 min | — | 12¢ | ❌ Lost | -$0.15 |
| 12/8 8:59:52 PM | PLATINUM | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 8:59:52 PM | BRENT | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 8:59:52 PM | SILVER | DOWN | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 8:59:52 PM | GOLD | DOWN | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 8:59:52 PM | EURUSD | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 8:59:26 PM | WTI | DOWN | 34 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 8:59:26 PM | GBPUSD | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 8:58:52 PM | USDCAD | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 8:58:20 PM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 8:57:28 PM | AUDUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
