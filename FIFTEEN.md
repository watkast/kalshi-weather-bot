# 15-Minute 1¢ Study

*Updated Tue Dec 15, 2:03 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5683 finished bets | 1% | $184.35 | +30% | +3.24¢ | $70.55 / $113.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5413 | $86.20 | +15% |
| Volatility model ≥ 2%, hold to the close | 10693 | -$63.05 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5683 | -$74.90 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79988 | 79918 | 286 (0%) | 1.07% | -$5,643.40 (-58%) | Hold to the close: -$5,643.40 (-58%) |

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
| Volatility model | 47047 | 4.5% | 0.4% (182) | -667% | ❌ Worse |
| Momentum model | 47047 | 4.4% | 0.4% (182) | -690% | ❌ Worse |
| Mean-reversion model | 47047 | 7.9% | 0.4% (182) | -815% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47047 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10693 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5683 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3282 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8892 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5413 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3525 | 31 | +28% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19338 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13469 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8884 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47259 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18937 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13722 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79918 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,643.40 | -58% | — |
| Sell at 2¢ | 3350 | 4% | -$8,440.40 | -87% | 47 sec |
| Sell at 3¢ | 2237 | 3% | -$8,438.97 | -87% | 49 sec |
| Sell at 5¢ | 1505 | 2% | -$8,305.15 | -86% | 63 sec |
| Sell at 10¢ | 904 | 1% | -$8,015.16 | -83% | 66 sec |
| Sell at 25¢ | 485 | 1% | -$7,412.05 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,755.40 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4375 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26096 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19699 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29735 | 72 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5283 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5277 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5266 | 21 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 5260 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5257 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5255 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5222 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5221 | 25 | 5% | 2% | -34% | -86% | -87% |
| NEAR | 5218 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2766 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2754 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2706 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2459 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2408 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2369 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2317 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2301 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2291 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2230 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1902 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1790 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1414 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 645 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 639 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 619 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 586 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 241 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40584 | 152 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39334 | 134 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6521 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7235 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11401 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15133 | 62 | 7% | 3% | -53% | -86% | -86% |
| Over 0.5% | 6954 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20192 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22002 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,306 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 1:59:47 AM | NEAR | DOWN | 12 sec | -0.097% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:47 AM | 5YRRATE | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:47 AM | WTI | DOWN | 12 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:59:31 AM | GOLD | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:59:31 AM | NATGAS | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:57 AM | PALLADIUM | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:41 AM | USDMXN | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:41 AM | EURUSD | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:41 AM | SILVER | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:25 AM | COPPER | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:25 AM | ZEC | DOWN | 1.6 min | +0.409% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:58:05 AM | USDCAD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:57:49 AM | GBPUSD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:57:33 AM | AUDUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:54:46 AM | DOGE | DOWN | 5.2 min | +0.523% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:54:30 AM | HYPE | DOWN | 5.5 min | +0.713% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:54:14 AM | XRP | DOWN | 5.8 min | +0.558% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:53:27 AM | ETH | DOWN | 6.5 min | +0.644% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:53:27 AM | SOL | DOWN | 6.5 min | +0.810% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:53:27 AM | BTC | DOWN | 6.5 min | +0.697% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:53:27 AM | BNB | DOWN | 6.5 min | +0.622% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:52 AM | XRP | DOWN | 7 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:44:52 AM | USDCAD | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:52 AM | BRENT | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:36 AM | NEAR | DOWN | 24 sec | +0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:44:36 AM | PLATINUM | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:36 AM | ZEC | UP | 24 sec | -0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/15 1:44:20 AM | GOLD | UP | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:04 AM | PALLADIUM | UP | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 1:44:04 AM | USDMXN | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
