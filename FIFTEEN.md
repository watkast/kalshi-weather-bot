# 15-Minute 1¢ Study

*Updated Fri Dec 4, 1:47 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5317 finished bets | 1% | $207.55 | +36% | +3.90¢ | $90.20 / $117.35 |

*Expect about **79 buys a day** (~$11.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5038 | $95.70 | +18% |
| Volatility model ≥ 2%, hold to the close | 9902 | $14.00 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5317 | -$51.20 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72979 | 72928 | 269 (0%) | 1.07% | -$5,055.20 (-57%) | Hold to the close: -$5,055.20 (-57%) |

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
| Volatility model | 42994 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 42994 | 4.5% | 0.4% (173) | -686% | ❌ Worse |
| Mean-reversion model | 42994 | 7.9% | 0.4% (173) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42994 | 173 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9902 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5317 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3079 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8246 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5038 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3284 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17635 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12294 | 97 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8160 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43206 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17389 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12333 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72928 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,055.20 | -57% | — |
| Sell at 2¢ | 2997 | 4% | -$7,719.98 | -88% | 47 sec |
| Sell at 3¢ | 2023 | 3% | -$7,710.23 | -87% | 49 sec |
| Sell at 5¢ | 1366 | 2% | -$7,583.30 | -86% | 63 sec |
| Sell at 10¢ | 834 | 1% | -$7,294.66 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,733.01 | -76% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,085.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3866 | 19 | 10% | 4% | -53% | -82% | -83% |
| 2–5 min | 23646 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18088 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27315 | 70 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4839 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4820 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4816 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4807 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4806 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4801 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4776 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4772 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4769 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2555 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2546 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2500 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2267 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2227 | 7 | 2% | 1% | -71% | -92% | -91% |
| GBPUSD | 2162 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2146 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2126 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2101 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2055 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1707 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1594 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1219 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 593 | 2 | 3% | 1% | -69% | -79% | -77% |
| 30YRRATE | 556 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 544 | 4 | 4% | 2% | -31% | -59% | -59% |
| 5YRRATE | 538 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 125 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37098 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35830 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6227 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6834 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10684 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13635 | 59 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 5811 | 26 | 7% | 3% | -53% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18193 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,125 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 1:44:54 AM | 2YRRATE | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:44:38 AM | GBPUSD | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:44:02 AM | EURUSD | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:44:02 AM | HYPE | UP | 58 sec | -0.265% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:43:31 AM | BRENT | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:43:31 AM | 10YRRATE | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:43:13 AM | 30YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:43:13 AM | WTI | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:42:05 AM | PALLADIUM | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:41:49 AM | SILVER | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:41:18 AM | BTC | DOWN | 3.7 min | +1.435% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:41:18 AM | XRP | DOWN | 3.7 min | +0.806% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:41:18 AM | ZEC | DOWN | 3.7 min | +1.472% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:41:18 AM | DOGE | DOWN | 3.7 min | +0.905% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:41:18 AM | GOLD | DOWN | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:40:12 AM | USDJPY | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:40:12 AM | PLATINUM | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:39:38 AM | BNB | DOWN | 5.4 min | +1.212% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:39:22 AM | NEAR | DOWN | 5.6 min | +1.747% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:39:07 AM | COPPER | DOWN | 5.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:36:27 AM | HYPE | DOWN | 8.5 min | +1.883% | 100¢ | ✅ Won | $13.85 |
| 12/4 1:35:39 AM | SOL | DOWN | 9.3 min | +1.529% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 1:35:03 AM | ETH | DOWN | 9.9 min | +1.726% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 1:29:49 AM | 2YRRATE | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:29:33 AM | USDJPY | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:59 AM | NATGAS | UP | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:43 AM | BRENT | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:27 AM | WTI | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:52 AM | ETH | UP | 2.1 min | -0.473% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:36 AM | BTC | UP | 2.4 min | -0.847% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
