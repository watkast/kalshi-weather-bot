# 15-Minute 1¢ Study

*Updated Tue Dec 15, 3:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5689 finished bets | 1% | $183.75 | +30% | +3.23¢ | $70.25 / $113.50 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5420 | $85.30 | +15% |
| Volatility model ≥ 2%, hold to the close | 10706 | -$64.70 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5689 | -$75.50 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80080 | 80010 | 286 (0%) | 1.07% | -$5,655.85 (-59%) | Hold to the close: -$5,655.85 (-59%) |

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
| Volatility model | 47082 | 4.5% | 0.4% (182) | -667% | ❌ Worse |
| Momentum model | 47082 | 4.4% | 0.4% (182) | -690% | ❌ Worse |
| Mean-reversion model | 47082 | 7.9% | 0.4% (182) | -815% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47082 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10706 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5689 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3284 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8905 | 65 | -9% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5420 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3527 | 31 | +28% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19358 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13486 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8894 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47294 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18961 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13755 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80010 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,655.85 | -59% | — |
| Sell at 2¢ | 3354 | 4% | -$8,451.81 | -87% | 47 sec |
| Sell at 3¢ | 2239 | 3% | -$8,450.64 | -87% | 49 sec |
| Sell at 5¢ | 1507 | 2% | -$8,316.30 | -86% | 63 sec |
| Sell at 10¢ | 904 | 1% | -$8,027.61 | -83% | 66 sec |
| Sell at 25¢ | 485 | 1% | -$7,424.50 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,767.85 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4384 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26128 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19718 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29767 | 72 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5287 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5280 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5270 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5264 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5261 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5259 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5226 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5225 | 25 | 5% | 2% | -34% | -86% | -87% |
| NEAR | 5222 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2770 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2757 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2709 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2462 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2411 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2373 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2319 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2304 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2294 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2232 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1906 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1793 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1418 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 648 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 642 | 1 | 2% | 1% | -85% | -96% | -94% |
| 5YRRATE | 622 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 589 | 4 | 3% | 2% | -37% | -62% | -62% |
| USDMXN | 245 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40623 | 152 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39387 | 134 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6524 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7239 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11406 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15150 | 62 | 7% | 3% | -53% | -86% | -86% |
| Over 0.5% | 6960 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20284 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22002 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,302 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 2:59:44 AM | BRENT | DOWN | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:59:44 AM | NEAR | DOWN | 16 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/15 2:59:28 AM | WTI | DOWN | 32 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:59:28 AM | USDMXN | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:59:28 AM | ZEC | DOWN | 32 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/15 2:58:37 AM | USDJPY | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:58:22 AM | 5YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:58:22 AM | DOGE | UP | 1.6 min | -0.235% | 5¢ | ❌ Lost | -$0.15 |
| 12/15 2:58:04 AM | XRP | DOWN | 1.9 min | +0.176% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:58:04 AM | AUDUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:58:04 AM | PALLADIUM | UP | 1.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/15 2:57:32 AM | BNB | DOWN | 2.5 min | +0.123% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:57:32 AM | NATGAS | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:57:17 AM | ETH | DOWN | 2.7 min | +0.227% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:56:43 AM | SOL | UP | 3.3 min | -0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:56:27 AM | 10YRRATE | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:56:27 AM | PLATINUM | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:56:27 AM | 30YRRATE | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:56:12 AM | 2YRRATE | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:56:12 AM | BTC | DOWN | 3.8 min | +0.294% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:54:52 AM | USDCAD | UP | 5.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:54:01 AM | EURUSD | DOWN | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:53:47 AM | SILVER | DOWN | 6.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:53:29 AM | GOLD | DOWN | 6.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 2:52:24 AM | GBPUSD | DOWN | 7.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:44:51 AM | XRP | DOWN | 9 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/15 2:44:51 AM | BNB | UP | 9 sec | -0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/15 2:44:35 AM | USDJPY | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 2:44:35 AM | NEAR | DOWN | 25 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/15 2:44:35 AM | HYPE | DOWN | 25 sec | +0.008% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
