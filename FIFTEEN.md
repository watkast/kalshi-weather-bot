# 15-Minute 1¢ Study

*Updated Mon Dec 28, 7:03 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6716 finished bets | 1% | $141.10 | +19% | +2.10¢ | $115.00 / $26.10 |

*Expect about **73 buys a day** (~$10.98/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6341 | $72.70 | +11% |
| Momentum model ≥ 2%, hold to the close | 10411 | -$110.95 | -9% |
| Volatility model ≥ 2%, hold to the close | 12634 | -$111.15 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94558 | 94469 | 354 (0%) | 1.07% | -$6,414.30 (-56%) | Hold to the close: -$6,414.30 (-56%) |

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
| Volatility model | 55448 | 4.5% | 0.4% (225) | -641% | ❌ Worse |
| Momentum model | 55448 | 4.4% | 0.4% (225) | -664% | ❌ Worse |
| Mean-reversion model | 55448 | 7.9% | 0.4% (225) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55448 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12634 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6716 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3885 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10411 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6341 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4122 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22929 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16005 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10568 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55707 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22170 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16592 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94469 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,414.30 | -56% | — |
| Sell at 2¢ | 4075 | 4% | -$9,862.80 | -87% | 47 sec |
| Sell at 3¢ | 2737 | 3% | -$9,854.87 | -87% | 49 sec |
| Sell at 5¢ | 1811 | 2% | -$9,717.15 | -85% | 63 sec |
| Sell at 10¢ | 1072 | 1% | -$9,363.98 | -82% | 66 sec |
| Sell at 25¢ | 582 | 1% | -$8,631.88 | -76% | 80 sec |
| Sell at 50¢ | 370 | 0% | -$7,780.80 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5491 | 22 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 31036 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22861 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35066 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6219 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6217 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6209 | 27 | 7% | 3% | -44% | -82% | -82% |
| SOL | 6198 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6198 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6194 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6165 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6157 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6150 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3239 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3172 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3105 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2830 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2781 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2755 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2695 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2686 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2676 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2587 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2303 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2162 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1856 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 532 | 1 | 2% | 1% | -82% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47724 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46745 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7453 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8422 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13525 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18194 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8051 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25800 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,648 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 6:59:59 PM | AUDUSD | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:59 PM | BRENT | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:59 PM | COPPER | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:59 PM | NEAR | UP | 0 sec | -0.204% | 0¢ | ❌ Lost | $0.00 |
| 12/28 6:59:59 PM | WTI | DOWN | 0 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 6:59:43 PM | NATGAS | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:43 PM | PALLADIUM | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:26 PM | BTC | UP | 34 sec | -0.089% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:26 PM | ETH | UP | 34 sec | -0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/28 6:59:10 PM | BNB | UP | 50 sec | -0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/28 6:59:10 PM | HYPE | UP | 50 sec | -0.078% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:10 PM | PLATINUM | UP | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:10 PM | SOL | DOWN | 50 sec | +0.077% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 6:59:10 PM | ZEC | DOWN | 50 sec | +0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/28 6:58:54 PM | EURUSD | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:58:54 PM | USDMXN | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:58:37 PM | XRP | UP | 82 sec | -0.143% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 6:57:28 PM | USDCAD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:56:01 PM | GBPUSD | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 6:55:29 PM | GOLD | UP | 4.5 min | — | 7¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:37 PM | BNB | DOWN | 23 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:14:37 PM | BTC | DOWN | 23 sec | +0.045% | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:14:37 PM | HYPE | DOWN | 23 sec | +0.077% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:14:37 PM | USDJPY | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:13:42 PM | SOL | DOWN | 77 sec | +0.133% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:13:04 PM | NEAR | UP | 1.9 min | -0.469% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:10:47 PM | XRP | DOWN | 4.2 min | +0.288% | 3¢ | ❌ Lost | -$0.15 |
| 12/28 3:10:15 PM | ETH | DOWN | 4.7 min | +0.256% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:53 PM | PLATINUM | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:53 PM | USDMXN | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
