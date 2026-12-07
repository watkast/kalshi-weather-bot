# 15-Minute 1¢ Study

*Updated Sun Dec 6, 6:22 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5406 finished bets | 1% | $211.95 | +36% | +3.92¢ | $84.65 / $127.30 |

*Expect about **78 buys a day** (~$11.63/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5145 | $97.85 | +18% |
| Volatility model ≥ 2%, hold to the close | 10131 | -$0.65 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5406 | -$47.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74905 | 74854 | 274 (0%) | 1.07% | -$5,208.55 (-58%) | Hold to the close: -$5,208.55 (-58%) |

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
| Volatility model | 44414 | 4.5% | 0.4% (178) | -652% | ❌ Worse |
| Momentum model | 44414 | 4.4% | 0.4% (178) | -676% | ❌ Worse |
| Mean-reversion model | 44414 | 7.9% | 0.4% (178) | -796% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44414 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10131 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5406 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3118 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8448 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5145 | 46 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3339 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18213 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12676 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8386 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44626 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17672 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12556 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74854 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,208.55 | -58% | — |
| Sell at 2¢ | 3107 | 4% | -$7,914.73 | -88% | 47 sec |
| Sell at 3¢ | 2078 | 3% | -$7,912.13 | -87% | 49 sec |
| Sell at 5¢ | 1401 | 2% | -$7,783.90 | -86% | 63 sec |
| Sell at 10¢ | 847 | 1% | -$7,500.98 | -83% | 65 sec |
| Sell at 25¢ | 460 | 1% | -$6,919.95 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,262.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4015 | 19 | 11% | 4% | -55% | -81% | -83% |
| 2–5 min | 24371 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18511 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27944 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4994 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4979 | 17 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4974 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4967 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4965 | 23 | 5% | 2% | -40% | -86% | -86% |
| ETH | 4959 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4932 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4928 | 20 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4928 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2598 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2587 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2532 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2299 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2253 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2191 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2176 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2156 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2136 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2082 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1739 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1626 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1262 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 143 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38104 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36750 | 132 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6270 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6903 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10824 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14089 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6525 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20426 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,289 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 6:14:40 PM | WTI | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:14:40 PM | NATGAS | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:14:08 PM | BTC | UP | 52 sec | -0.181% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:14:08 PM | PALLADIUM | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:14:08 PM | BRENT | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:53 PM | SOL | UP | 66 sec | -0.296% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:53 PM | USDJPY | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:53 PM | AUDUSD | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:18 PM | DOGE | UP | 1.7 min | -0.321% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:18 PM | USDMXN | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:18 PM | BNB | UP | 1.7 min | -0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:02 PM | NEAR | UP | 1.9 min | -0.739% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:13:02 PM | HYPE | UP | 1.9 min | -0.704% | 0¢ | ❌ Lost | $0.00 |
| 12/6 6:13:02 PM | XRP | UP | 1.9 min | -0.404% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:12:46 PM | PLATINUM | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:12:46 PM | GOLD | UP | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:12:46 PM | GBPUSD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:11:51 PM | SILVER | UP | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 6:09:54 PM | ETH | UP | 5.1 min | -0.871% | 25¢ | ❌ Lost | -$0.15 |
| 12/6 6:09:22 PM | COPPER | UP | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 6:06:34 PM | EURUSD | DOWN | 8.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:59:55 PM | NATGAS | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:58:48 PM | COPPER | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:58:48 PM | AUDUSD | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:58:32 PM | ZEC | UP | 88 sec | -0.547% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:58:11 PM | ETH | UP | 1.8 min | -0.439% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:58:11 PM | SILVER | UP | 1.8 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 5:58:11 PM | NEAR | UP | 1.8 min | -0.553% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 5:57:55 PM | PLATINUM | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 5:57:55 PM | USDMXN | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
