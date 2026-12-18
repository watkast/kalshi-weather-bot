# 15-Minute 1¢ Study

*Updated Fri Dec 18, 1:09 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5864 finished bets | 1% | $221.60 | +35% | +3.78¢ | $89.40 / $132.20 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5590 | $138.05 | +23% |
| Volatility model ≥ 2%, hold to the close | 11054 | $7.25 | +1% |
| Momentum model ≥ 2%, hold to the close | 9207 | -$16.00 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83947 | 83866 | 315 (0%) | 1.07% | -$5,719.35 (-56%) | Hold to the close: -$5,719.35 (-56%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 48795 | 4.5% | 0.4% (201) | -635% | ❌ Worse |
| Momentum model | 48795 | 4.4% | 0.4% (201) | -657% | ❌ Worse |
| Mean-reversion model | 48795 | 7.9% | 0.4% (201) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48795 | 201 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11054 | 94 | +1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5864 | 61 | +35% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3384 | 38 | +69% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9207 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5590 | 52 | +23% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3643 | 34 | +36% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20068 | 132 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13978 | 108 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9219 | 79 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49007 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20034 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14825 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83866 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 315 | 0% | -$5,719.35 | -56% | — |
| Sell at 2¢ | 3544 | 4% | -$8,857.91 | -87% | 47 sec |
| Sell at 3¢ | 2376 | 3% | -$8,852.71 | -87% | 49 sec |
| Sell at 5¢ | 1596 | 2% | -$8,713.95 | -86% | 63 sec |
| Sell at 10¢ | 957 | 1% | -$8,399.68 | -83% | 65 sec |
| Sell at 25¢ | 521 | 1% | -$7,746.84 | -76% | 80 sec |
| Sell at 50¢ | 330 | 0% | -$6,991.85 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4718 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27399 | 141 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20493 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31243 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5478 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5472 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5461 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5456 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5454 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5445 | 26 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5419 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5414 | 28 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5408 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2908 | 10 | 6% | 2% | -58% | -82% | -83% |
| WTI | 2907 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2851 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2590 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2543 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2517 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2449 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2438 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2429 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2357 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2047 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1930 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1543 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 704 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 702 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 677 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 635 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 360 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 272 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42477 | 171 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 41389 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6678 | 26 | 2% | 1% | -26% | -80% | -80% |
| 0.05–0.1% | 7430 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11780 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15849 | 73 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7255 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20253 | 99 | 4% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,222 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 1:09:13 PM | ZEC | DOWN | 5.8 min | +0.851% | — | In play | — |
| 12/18 12:59:47 PM | HYPE | UP | 12 sec | -0.001% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:31 PM | DOGE | UP | 29 sec | -0.143% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:59:31 PM | XRP | UP | 29 sec | -0.078% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:31 PM | BTC | DOWN | 29 sec | +0.101% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:31 PM | USDJPY | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:14 PM | NEAR | DOWN | 45 sec | +0.145% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:14 PM | COPPER | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:14 PM | USDCAD | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:59:14 PM | NATGAS | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:58:42 PM | WTI | DOWN | 77 sec | — | 8¢ | ❌ Lost | -$0.15 |
| 12/18 12:58:42 PM | ZEC | DOWN | 77 sec | +0.267% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:58:26 PM | BRENT | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 12:58:09 PM | INX | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:55:29 PM | ETH | UP | 4.5 min | -0.417% | 5¢ | ❌ Lost | -$0.15 |
| 12/18 12:55:29 PM | BTC | UP | 4.5 min | -0.387% | 100¢ | ✅ Won | $13.85 |
| 12/18 12:55:13 PM | BNB | UP | 4.8 min | -0.387% | 93¢ | ✅ Won | $13.85 |
| 12/18 12:53:03 PM | SOL | UP | 6.9 min | -0.695% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:51 PM | EURUSD | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:51 PM | BNB | DOWN | 8 sec | -0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:44:35 PM | XRP | DOWN | 25 sec | +0.052% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:35 PM | NEAR | DOWN | 25 sec | +0.030% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:35 PM | INX | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:18 PM | USDCAD | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:18 PM | HYPE | DOWN | 41 sec | +0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:44:18 PM | WTI | DOWN | 41 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 12:44:18 PM | USDJPY | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:18 PM | COPPER | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:18 PM | AUDUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 12:44:18 PM | DOGE | UP | 41 sec | -0.090% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
