# 15-Minute 1¢ Study

*Updated Fri Dec 18, 10:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5857 finished bets | 1% | $208.20 | +33% | +3.55¢ | $90.00 / $118.20 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5582 | $124.65 | +21% |
| Volatility model ≥ 2%, hold to the close | 11041 | -$5.70 | -0% |
| Momentum model ≥ 2%, hold to the close | 9196 | -$29.10 | -3% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83818 | 83738 | 311 (0%) | 1.07% | -$5,759.90 (-57%) | Hold to the close: -$5,759.90 (-57%) |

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
| Volatility model | 48740 | 4.5% | 0.4% (198) | -639% | ❌ Worse |
| Momentum model | 48740 | 4.4% | 0.4% (198) | -662% | ❌ Worse |
| Mean-reversion model | 48740 | 7.9% | 0.4% (198) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48740 | 198 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11041 | 93 | -0% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5857 | 60 | +33% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3378 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9196 | 72 | -3% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5582 | 51 | +21% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3637 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20044 | 130 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13960 | 106 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9207 | 77 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48952 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19995 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14791 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83738 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 311 | 0% | -$5,759.90 | -57% | — |
| Sell at 2¢ | 3536 | 4% | -$8,844.54 | -87% | 47 sec |
| Sell at 3¢ | 2369 | 3% | -$8,839.99 | -87% | 49 sec |
| Sell at 5¢ | 1589 | 2% | -$8,703.05 | -86% | 63 sec |
| Sell at 10¢ | 953 | 1% | -$8,389.47 | -83% | 65 sec |
| Sell at 25¢ | 517 | 1% | -$7,744.63 | -77% | 80 sec |
| Sell at 50¢ | 326 | 0% | -$7,003.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4717 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27364 | 139 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20475 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31169 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5472 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5466 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5456 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5450 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5447 | 24 | 7% | 3% | -44% | -82% | -82% |
| BNB | 5439 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5413 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5407 | 27 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5402 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2905 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2901 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2846 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2587 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2539 | 8 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2515 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2443 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2433 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2424 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2352 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2044 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1926 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1537 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 703 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 701 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 676 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 632 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 356 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 266 | 1 | 3% | 1% | -65% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42412 | 168 | 4% | 2% | -54% | -88% | -88% |
| DOWN (bought NO) | 41326 | 143 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6670 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7420 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11765 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15830 | 71 | 7% | 3% | -48% | -85% | -85% |
| Over 0.5% | 7252 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19467 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,226 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 10:44:37 AM | 10YRRATE | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:44:37 AM | USDJPY | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:44:18 AM | EURUSD | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:44:11 AM | 5YRRATE | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:43:37 AM | NATGAS | DOWN | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:43:21 AM | WTI | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:43:01 AM | USDCAD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:42:59 AM | HYPE | DOWN | 2.0 min | +0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:42:54 AM | PLATINUM | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:42:54 AM | PALLADIUM | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:42:40 AM | 30YRRATE | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:42:38 AM | BRENT | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:41:39 AM | GOLD | DOWN | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:41:08 AM | INX | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:40:34 AM | USDMXN | UP | 4.4 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/18 10:40:02 AM | NEAR | DOWN | 5.0 min | +0.730% | 1¢ | ❌ Lost | $0.00 |
| 12/18 10:39:43 AM | SILVER | DOWN | 5.3 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/18 10:39:43 AM | ETH | DOWN | 5.3 min | +0.772% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:39:43 AM | ZEC | DOWN | 5.3 min | +0.838% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:38:47 AM | BTC | DOWN | 6.2 min | +0.811% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:37:29 AM | BNB | DOWN | 7.5 min | +0.534% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:37:23 AM | DOGE | DOWN | 7.6 min | +0.817% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:37:23 AM | XRP | DOWN | 7.6 min | +0.709% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:37:23 AM | SOL | DOWN | 7.6 min | +0.916% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:29:45 AM | SOL | DOWN | 15 sec | +0.105% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:29:31 AM | HYPE | DOWN | 29 sec | +0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:29:21 AM | GBPUSD | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:29:19 AM | BTC | DOWN | 41 sec | +0.145% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:29:11 AM | BNB | UP | 49 sec | -0.195% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:29:02 AM | DOGE | UP | 57 sec | -0.175% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
