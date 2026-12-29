# 15-Minute 1¢ Study

*Updated Mon Dec 28, 11:39 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6730 finished bets | 1% | $153.60 | +21% | +2.28¢ | $114.25 / $39.35 |

*Expect about **73 buys a day** (~$10.98/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6356 | $71.05 | +11% |
| Momentum model ≥ 2%, hold to the close | 10438 | -$100.40 | -9% |
| Volatility model ≥ 2%, hold to the close | 12663 | -$100.90 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94898 | 94809 | 357 (0%) | 1.07% | -$6,414.45 (-56%) | Hold to the close: -$6,414.45 (-56%) |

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
| Volatility model | 55602 | 4.5% | 0.4% (226) | -639% | ❌ Worse |
| Momentum model | 55602 | 4.4% | 0.4% (226) | -663% | ❌ Worse |
| Mean-reversion model | 55602 | 7.9% | 0.4% (226) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55602 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12663 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6730 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3893 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10438 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6356 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4129 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22976 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16039 | 119 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10583 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55861 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22277 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16671 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94809 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 357 | 0% | -$6,414.45 | -56% | — |
| Sell at 2¢ | 4101 | 4% | -$9,898.19 | -87% | 47 sec |
| Sell at 3¢ | 2755 | 3% | -$9,876.00 | -87% | 49 sec |
| Sell at 5¢ | 1821 | 2% | -$9,738.80 | -85% | 63 sec |
| Sell at 10¢ | 1076 | 1% | -$9,372.89 | -82% | 66 sec |
| Sell at 25¢ | 583 | 1% | -$8,642.72 | -76% | 80 sec |
| Sell at 50¢ | 371 | 0% | -$7,788.20 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5523 | 22 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 31155 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22924 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35192 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6236 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6235 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6228 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6216 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6215 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6210 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6182 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6172 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6167 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3252 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3184 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3120 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2846 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2794 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2769 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2706 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2700 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2690 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2601 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2318 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2177 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1868 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 540 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47900 | 195 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46909 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7477 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8447 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13561 | 50 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18251 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8063 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26140 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,640 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 11:29:46 PM | COPPER | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:29:46 PM | HYPE | UP | 13 sec | -0.049% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:29:12 PM | PLATINUM | UP | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:28:52 PM | ETH | UP | 67 sec | -0.110% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:28:36 PM | BTC | UP | 83 sec | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:28:36 PM | SOL | UP | 83 sec | -0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:28:36 PM | XRP | UP | 83 sec | -0.182% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:28:20 PM | EURUSD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:28:04 PM | AUDUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:28:04 PM | SILVER | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:27:31 PM | BNB | UP | 2.5 min | -0.153% | 4¢ | ❌ Lost | -$0.15 |
| 12/28 11:27:15 PM | PALLADIUM | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:26:38 PM | DOGE | UP | 3.4 min | -0.336% | 2¢ | ❌ Lost | -$0.15 |
| 12/28 11:26:22 PM | GBPUSD | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:26:22 PM | USDCAD | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:25:33 PM | NEAR | UP | 4.4 min | -0.940% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:25:33 PM | ZEC | UP | 4.4 min | -0.359% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:25:17 PM | WTI | UP | 4.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:24:26 PM | BRENT | UP | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:14:46 PM | NATGAS | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:14:46 PM | USDCAD | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:14:46 PM | USDJPY | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:14:30 PM | DOGE | DOWN | 29 sec | +0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:14:13 PM | ETH | UP | 47 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:13:51 PM | GBPUSD | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:13:19 PM | COPPER | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:13:19 PM | USDMXN | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:13:19 PM | XRP | DOWN | 1.7 min | +0.130% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:13:03 PM | BNB | DOWN | 1.9 min | +0.089% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:13:03 PM | SOL | DOWN | 1.9 min | +0.186% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
