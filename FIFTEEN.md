# 15-Minute 1¢ Study

*Updated Fri Dec 18, 5:48 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5835 finished bets | 1% | $196.60 | +31% | +3.37¢ | $91.05 / $105.55 |

*Expect about **72 buys a day** (~$10.78/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5568 | $111.85 | +19% |
| Volatility model ≥ 2%, hold to the close | 10992 | -$41.55 | -3% |
| Momentum model ≥ 2%, hold to the close | 9162 | -$67.65 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83435 | 83355 | 307 (0%) | 1.07% | -$5,770.15 (-57%) | Hold to the close: -$5,770.15 (-57%) |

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
| Volatility model | 48568 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48568 | 4.4% | 0.4% (194) | -671% | ❌ Worse |
| Mean-reversion model | 48568 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48568 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10992 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5835 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3373 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9162 | 69 | -7% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5568 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3629 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19963 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13905 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9169 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48780 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19894 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14681 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83355 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 307 | 0% | -$5,770.15 | -57% | — |
| Sell at 2¢ | 3515 | 4% | -$8,804.25 | -87% | 47 sec |
| Sell at 3¢ | 2352 | 3% | -$8,800.87 | -87% | 49 sec |
| Sell at 5¢ | 1576 | 2% | -$8,665.75 | -86% | 63 sec |
| Sell at 10¢ | 945 | 1% | -$8,354.20 | -83% | 65 sec |
| Sell at 25¢ | 511 | 1% | -$7,718.74 | -77% | 80 sec |
| Sell at 50¢ | 322 | 0% | -$6,984.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4680 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27211 | 135 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20398 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31053 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5454 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5447 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5437 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5431 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5427 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5420 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5393 | 18 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5386 | 26 | 5% | 2% | -33% | -86% | -88% |
| NEAR | 5385 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2892 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2887 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2835 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2573 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2525 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2501 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2434 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2422 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2410 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2341 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2035 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1914 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1522 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 694 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 692 | 1 | 2% | 1% | -87% | -96% | -94% |
| 5YRRATE | 669 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 625 | 4 | 3% | 1% | -40% | -65% | -64% |
| USDMXN | 347 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42230 | 165 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41125 | 142 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6661 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7415 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11748 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15749 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7192 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20941 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,240 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 5:44:58 AM | PLATINUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:30 AM | SILVER | DOWN | 30 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:20 AM | SOL | DOWN | 40 sec | +0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/18 5:44:04 AM | DOGE | DOWN | 56 sec | +0.083% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:04 AM | ETH | UP | 56 sec | -0.167% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:04 AM | NATGAS | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:04 AM | ZEC | DOWN | 56 sec | +0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:38 AM | BNB | UP | 82 sec | -0.203% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:36 AM | BTC | UP | 84 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/18 5:43:24 AM | EURUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:08 AM | GBPUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:08 AM | PALLADIUM | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:00 AM | BRENT | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:42:54 AM | 30YRRATE | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:42:54 AM | GOLD | DOWN | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:42:36 AM | WTI | DOWN | 2.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:42:36 AM | AUDUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:41:29 AM | USDJPY | UP | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:40:41 AM | XRP | UP | 4.3 min | -0.276% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:38:58 AM | USDCAD | UP | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 4:43:21 AM | ZEC | UP | 1.6 min | -0.197% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 4:43:21 AM | BNB | UP | 1.6 min | -0.180% | 4¢ | ❌ Lost | -$0.15 |
| 12/18 4:42:49 AM | SOL | UP | 2.2 min | -0.217% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 4:42:33 AM | NATGAS | UP | 2.5 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/18 4:42:33 AM | DOGE | UP | 2.5 min | -0.183% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 4:42:14 AM | 10YRRATE | UP | 2.8 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/18 4:41:42 AM | USDJPY | UP | 3.3 min | — | 74¢ | ✅ Won | $13.85 |
| 12/18 4:40:42 AM | USDMXN | UP | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 4:29:54 AM | DOGE | UP | 5 sec | -0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/18 4:29:54 AM | EURUSD | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
