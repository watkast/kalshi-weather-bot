# 15-Minute 1¢ Study

*Updated Thu Dec 31, 6:32 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6861 finished bets | 1% | $140.70 | +19% | +2.05¢ | $120.90 / $19.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6479 | $72.90 | +11% |
| Momentum model ≥ 2%, hold to the close | 10653 | -$110.10 | -9% |
| Volatility model ≥ 2%, hold to the close | 12949 | -$121.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97921 | 97830 | 374 (0%) | 1.07% | -$6,545.30 (-56%) | Hold to the close: -$6,545.30 (-56%) |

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
| Volatility model | 56980 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 56980 | 4.3% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 56980 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56980 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12949 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6861 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3965 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10653 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6479 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4201 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23560 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16468 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10869 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57239 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23164 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17427 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97830 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 374 | 0% | -$6,545.30 | -56% | — |
| Sell at 2¢ | 4252 | 4% | -$10,199.78 | -87% | 47 sec |
| Sell at 3¢ | 2851 | 3% | -$10,165.41 | -86% | 49 sec |
| Sell at 5¢ | 1888 | 2% | -$9,994.10 | -85% | 63 sec |
| Sell at 10¢ | 1116 | 1% | -$9,577.34 | -81% | 66 sec |
| Sell at 25¢ | 602 | 1% | -$8,822.68 | -75% | 81 sec |
| Sell at 50¢ | 383 | 0% | -$7,936.05 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5823 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32221 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23562 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36208 | 98 | 1% | 0% | -60% | -86% | -85% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6391 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6385 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6380 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6371 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6368 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6364 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6331 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6329 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6320 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3363 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3299 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3237 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2969 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2896 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2870 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2815 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2794 | 9 | 2% | 1% | -70% | -80% | -76% |
| USDJPY | 2788 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2708 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2430 | 12 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 2285 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1979 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 844 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 808 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 806 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 722 | 4 | 3% | 2% | -48% | -69% | -68% |
| USDMXN | 616 | 2 | 2% | 1% | -70% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49450 | 207 | 5% | 2% | -51% | -87% | -86% |
| DOWN (bought NO) | 48380 | 167 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7604 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8615 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13899 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18807 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8252 | 34 | 7% | 3% | -57% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22744 | 105 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,607 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 6:29:56 AM | AUDUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | EURUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | NATGAS | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | SOL | DOWN | 3 sec | +0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:29:56 AM | USDCAD | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:40 AM | GOLD | UP | 20 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:40 AM | WTI | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:40 AM | ZEC | UP | 20 sec | -0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:29:17 AM | 2YRRATE | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:17 AM | DOGE | UP | 43 sec | -0.056% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:17 AM | GBPUSD | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:17 AM | NEAR | UP | 43 sec | -0.394% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:01 AM | ETH | UP | 59 sec | -0.079% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:28:30 AM | 5YRRATE | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:28:30 AM | BRENT | UP | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:28:30 AM | BTC | UP | 89 sec | -0.112% | 1¢ | ❌ Lost | $0.00 |
| 12/31 6:28:30 AM | PALLADIUM | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:28:30 AM | USDJPY | DOWN | 89 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:28:13 AM | PLATINUM | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:27:25 AM | XRP | UP | 2.6 min | -0.250% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:27:06 AM | 10YRRATE | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:27:06 AM | 30YRRATE | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:26:50 AM | HYPE | UP | 3.1 min | -0.366% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:26:18 AM | BNB | UP | 3.7 min | -0.209% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:26:18 AM | COPPER | UP | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:14:29 AM | PALLADIUM | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:14:29 AM | SOL | UP | 30 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:14:13 AM | COPPER | UP | 47 sec | — | 2¢ | ✅ Won | $13.85 |
| 12/31 6:14:13 AM | DOGE | UP | 47 sec | -0.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:13:56 AM | BNB | UP | 63 sec | -0.131% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
