# 15-Minute 1¢ Study

*Updated Fri Dec 18, 7:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5837 finished bets | 1% | $196.45 | +31% | +3.37¢ | $90.90 / $105.55 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5571 | $111.70 | +19% |
| Volatility model ≥ 2%, hold to the close | 10999 | -$42.45 | -3% |
| Momentum model ≥ 2%, hold to the close | 9169 | -$68.10 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83587 | 83507 | 307 (0%) | 1.07% | -$5,788.45 (-57%) | Hold to the close: -$5,788.45 (-57%) |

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
| Volatility model | 48636 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48636 | 4.4% | 0.4% (194) | -671% | ❌ Worse |
| Mean-reversion model | 48636 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48636 | 194 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10999 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5837 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3374 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9169 | 69 | -7% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5571 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3630 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19982 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13918 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9179 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48848 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19931 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14728 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83507 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 307 | 0% | -$5,788.45 | -57% | — |
| Sell at 2¢ | 3520 | 4% | -$8,821.25 | -87% | 47 sec |
| Sell at 3¢ | 2357 | 3% | -$8,817.22 | -87% | 49 sec |
| Sell at 5¢ | 1578 | 2% | -$8,682.75 | -86% | 63 sec |
| Sell at 10¢ | 945 | 1% | -$8,372.50 | -83% | 65 sec |
| Sell at 25¢ | 511 | 1% | -$7,737.04 | -77% | 80 sec |
| Sell at 50¢ | 322 | 0% | -$7,002.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4697 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27270 | 135 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20419 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31108 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5462 | 25 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5454 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5444 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5438 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5434 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5428 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5401 | 18 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5394 | 26 | 5% | 2% | -33% | -86% | -88% |
| NEAR | 5393 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2897 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2892 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2839 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2579 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2531 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2506 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2437 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2427 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2414 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2345 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2038 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1919 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1528 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 699 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 698 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 673 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 630 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 350 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42312 | 165 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41195 | 142 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6666 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7418 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11756 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15789 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7204 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19236 | 86 | 5% | 2% | -49% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,235 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 7:44:49 AM | 10YRRATE | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:44:49 AM | USDJPY | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:44:31 AM | HYPE | DOWN | 29 sec | +0.330% | 0¢ | ❌ Lost | $0.00 |
| 12/18 7:44:29 AM | AUDUSD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:44:25 AM | PALLADIUM | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:44:09 AM | EURUSD | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:44:09 AM | PLATINUM | DOWN | 51 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:44:03 AM | NEAR | DOWN | 57 sec | +0.321% | 0¢ | ❌ Lost | $0.00 |
| 12/18 7:44:01 AM | ETH | DOWN | 59 sec | +0.526% | 0¢ | ❌ Lost | $0.00 |
| 12/18 7:43:53 AM | 30YRRATE | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:43:49 AM | GOLD | UP | 71 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:43:00 AM | XRP | DOWN | 2.0 min | +0.239% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:42:48 AM | SOL | DOWN | 2.2 min | +0.307% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:42:42 AM | ZEC | DOWN | 2.3 min | +0.536% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:42:26 AM | NATGAS | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:41:30 AM | BTC | DOWN | 3.5 min | +0.558% | 0¢ | ❌ Lost | $0.00 |
| 12/18 7:41:17 AM | DOGE | DOWN | 3.7 min | +0.530% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:41:13 AM | BNB | DOWN | 3.8 min | +0.426% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:39:49 AM | GBPUSD | UP | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:29:25 AM | PALLADIUM | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:29:15 AM | PLATINUM | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:28:40 AM | WTI | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:27:06 AM | BRENT | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 7:26:04 AM | HYPE | DOWN | 3.9 min | +0.662% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:25:54 AM | SOL | DOWN | 4.1 min | +0.486% | 0¢ | ❌ Lost | $0.00 |
| 12/18 7:25:34 AM | BTC | DOWN | 4.4 min | +0.486% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:25:30 AM | ETH | DOWN | 4.5 min | +0.622% | 0¢ | ❌ Lost | $0.00 |
| 12/18 7:25:16 AM | BNB | DOWN | 4.7 min | +0.322% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:25:16 AM | DOGE | DOWN | 4.7 min | +0.342% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 7:24:59 AM | XRP | DOWN | 5.0 min | +0.307% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
