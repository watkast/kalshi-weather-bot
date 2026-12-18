# 15-Minute 1¢ Study

*Updated Fri Dec 18, 12:37 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5861 finished bets | 1% | $221.75 | +35% | +3.78¢ | $89.70 / $132.05 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5587 | $138.20 | +23% |
| Volatility model ≥ 2%, hold to the close | 11050 | $7.55 | +1% |
| Momentum model ≥ 2%, hold to the close | 9203 | -$15.70 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83907 | 83827 | 313 (0%) | 1.07% | -$5,742.55 (-57%) | Hold to the close: -$5,742.55 (-57%) |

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
| Volatility model | 48776 | 4.5% | 0.4% (199) | -638% | ❌ Worse |
| Momentum model | 48776 | 4.4% | 0.4% (199) | -661% | ❌ Worse |
| Mean-reversion model | 48776 | 7.9% | 0.4% (199) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48776 | 199 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11050 | 94 | +1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5861 | 61 | +35% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3382 | 38 | +69% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9203 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5587 | 52 | +23% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3641 | 34 | +36% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20062 | 131 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13973 | 107 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9216 | 78 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48988 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20022 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14817 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83827 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 313 | 0% | -$5,742.55 | -57% | — |
| Sell at 2¢ | 3540 | 4% | -$8,854.15 | -87% | 47 sec |
| Sell at 3¢ | 2372 | 3% | -$8,849.47 | -87% | 49 sec |
| Sell at 5¢ | 1592 | 2% | -$8,711.75 | -86% | 63 sec |
| Sell at 10¢ | 955 | 1% | -$8,397.50 | -83% | 65 sec |
| Sell at 25¢ | 519 | 1% | -$7,748.66 | -77% | 80 sec |
| Sell at 50¢ | 328 | 0% | -$7,000.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4717 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27391 | 139 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20485 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31221 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5476 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5470 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5459 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5454 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5452 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5443 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5417 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5411 | 27 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5406 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2907 | 10 | 6% | 2% | -58% | -82% | -83% |
| WTI | 2905 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2850 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2589 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2542 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2517 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2447 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2436 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2427 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2356 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2046 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1928 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1541 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 704 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 702 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 677 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 635 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 360 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 270 | 1 | 3% | 1% | -65% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42467 | 169 | 4% | 2% | -54% | -88% | -88% |
| DOWN (bought NO) | 41360 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6676 | 26 | 2% | 1% | -26% | -80% | -80% |
| 0.05–0.1% | 7425 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11776 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15842 | 71 | 7% | 3% | -48% | -85% | -85% |
| Over 0.5% | 7254 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20214 | 97 | 4% | 2% | -43% | -86% | -85% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,223 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 12:29:53 PM | 30YRRATE | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:37 PM | 2YRRATE | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:37 PM | INX | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:37 PM | BNB | DOWN | 22 sec | -0.043% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:21 PM | ETH | UP | 38 sec | -0.070% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:29:21 PM | BTC | UP | 38 sec | -0.039% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:21 PM | NEAR | UP | 38 sec | -0.192% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:05 PM | EURUSD | UP | 54 sec | — | 88¢ | ✅ Won | $13.85 |
| 12/18 12:29:05 PM | WTI | UP | 54 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:29:05 PM | ZEC | DOWN | 54 sec | +0.261% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:29:05 PM | USDMXN | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:28:47 PM | DOGE | DOWN | 73 sec | +0.166% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:28:31 PM | XRP | DOWN | 89 sec | +0.182% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:28:15 PM | NATGAS | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:28:15 PM | USDJPY | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:27:42 PM | USDCAD | DOWN | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:27:26 PM | PLATINUM | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:27:26 PM | BRENT | UP | 2.5 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/18 12:26:08 PM | PALLADIUM | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:25:18 PM | SILVER | UP | 4.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:25:18 PM | SOL | UP | 4.7 min | -0.447% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:25:18 PM | GOLD | UP | 4.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:25:18 PM | HYPE | UP | 4.7 min | -0.448% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:25:18 PM | COPPER | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:14:58 PM | EURUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:14:58 PM | GBPUSD | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:14:58 PM | BTC | DOWN | 1 sec | -0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:14:42 PM | SILVER | UP | 17 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:14:42 PM | XRP | UP | 17 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:14:42 PM | ETH | UP | 17 sec | -0.185% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
