# 15-Minute 1¢ Study

*Updated Thu Dec 24, 2:31 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6333 finished bets | 1% | $184.45 | +27% | +2.91¢ | $80.00 / $104.45 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6022 | $106.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 11929 | -$40.10 | -3% |
| Momentum model ≥ 2%, hold to the close | 9892 | -$79.25 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90700 | 90611 | 341 (0%) | 1.07% | -$6,156.05 (-56%) | Hold to the close: -$6,156.05 (-56%) |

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
| Volatility model | 52513 | 4.5% | 0.4% (217) | -636% | ❌ Worse |
| Momentum model | 52513 | 4.4% | 0.4% (217) | -661% | ❌ Worse |
| Mean-reversion model | 52513 | 7.9% | 0.4% (217) | -778% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52513 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11929 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6333 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3668 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9892 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6022 | 53 | +17% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3913 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21666 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15101 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9974 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52771 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21599 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16241 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90611 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 341 | 0% | -$6,156.05 | -56% | — |
| Sell at 2¢ | 3860 | 4% | -$9,506.45 | -87% | 47 sec |
| Sell at 3¢ | 2579 | 3% | -$9,504.24 | -87% | 49 sec |
| Sell at 5¢ | 1714 | 2% | -$9,367.95 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$9,021.16 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,326.31 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,518.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5186 | 21 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 29619 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22033 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33758 | 89 | 1% | 0% | -61% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5896 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5891 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5881 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5875 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5870 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5870 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5835 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5831 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5822 | 23 | 5% | 2% | -47% | -86% | -87% |
| WTI | 3124 | 11 | 4% | 2% | -56% | -79% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2625 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2608 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2113 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1750 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45816 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 44795 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7053 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7933 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12746 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17157 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7821 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21919 | 107 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,332 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 2:29:49 PM | EURUSD | UP | 11 sec | — | 0¢ | ✅ Won | $13.85 |
| 12/24 2:29:49 PM | WTI | UP | 11 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:29:49 PM | ZEC | DOWN | 11 sec | -0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:29:30 PM | BTC | UP | 30 sec | -0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:29:30 PM | ETH | UP | 30 sec | -0.041% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 2:29:30 PM | SOL | DOWN | 30 sec | +0.028% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 2:29:14 PM | NATGAS | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 2:29:14 PM | NEAR | UP | 46 sec | -0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:28:58 PM | BNB | UP | 62 sec | -0.087% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 2:28:41 PM | USDCAD | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 2:28:41 PM | XRP | DOWN | 78 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 2:14:44 PM | HYPE | DOWN | 15 sec | +0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:14:44 PM | NATGAS | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 2:14:44 PM | SOL | UP | 15 sec | -0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:14:44 PM | USDCAD | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 2:14:28 PM | BTC | UP | 32 sec | -0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:14:28 PM | USDJPY | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 2:14:28 PM | ZEC | DOWN | 32 sec | +0.185% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:14:09 PM | BNB | DOWN | 50 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/24 2:14:09 PM | DOGE | DOWN | 50 sec | +0.018% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 2:13:37 PM | ETH | DOWN | 82 sec | +0.118% | 3¢ | ❌ Lost | -$0.15 |
| 12/24 2:13:21 PM | WTI | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 2:11:55 PM | NEAR | UP | 3.1 min | -0.446% | 6¢ | ❌ Lost | -$0.15 |
| 12/24 2:09:32 PM | XRP | UP | 5.5 min | -0.475% | 3¢ | ❌ Lost | -$0.15 |
| 12/24 1:59:48 PM | AUDUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:59:48 PM | NATGAS | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:59:32 PM | GBPUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 1:59:16 PM | NEAR | DOWN | 44 sec | +0.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:59:16 PM | WTI | DOWN | 44 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 1:58:36 PM | EURUSD | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
