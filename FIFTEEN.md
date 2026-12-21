# 15-Minute 1¢ Study

*Updated Mon Dec 21, 12:53 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6167 finished bets | 1% | $188.00 | +28% | +3.05¢ | $87.95 / $100.05 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5862 | $108.50 | +18% |
| Volatility model ≥ 2%, hold to the close | 11582 | -$26.85 | -2% |
| Momentum model ≥ 2%, hold to the close | 9618 | -$62.65 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87095 | 87014 | 329 (0%) | 1.07% | -$5,884.70 (-56%) | Hold to the close: -$5,884.70 (-56%) |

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
| Volatility model | 50848 | 4.5% | 0.4% (211) | -639% | ❌ Worse |
| Momentum model | 50848 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 50848 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50848 | 211 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11582 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6167 | 61 | +28% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3573 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9618 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5862 | 52 | +18% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3814 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20979 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14614 | 112 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9650 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51105 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20591 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15318 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87014 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,884.70 | -56% | — |
| Sell at 2¢ | 3688 | 4% | -$9,153.82 | -87% | 47 sec |
| Sell at 3¢ | 2468 | 3% | -$9,150.18 | -87% | 49 sec |
| Sell at 5¢ | 1651 | 2% | -$9,011.55 | -86% | 63 sec |
| Sell at 10¢ | 990 | 1% | -$8,675.80 | -83% | 65 sec |
| Sell at 25¢ | 541 | 1% | -$7,999.99 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,209.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4944 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28447 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21202 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32407 | 85 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5711 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5705 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5691 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5689 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5687 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5684 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5654 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5645 | 30 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 5639 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2989 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2982 | 10 | 6% | 2% | -59% | -82% | -83% |
| SILVER | 2913 | 11 | 5% | 2% | -55% | -84% | -84% |
| PLATINUM | 2658 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2607 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2576 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2516 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2504 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2490 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2424 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2116 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1995 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1619 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 735 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 730 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 710 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 654 | 4 | 3% | 1% | -43% | -66% | -65% |
| USDMXN | 402 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 289 | 1 | 3% | 1% | -68% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44044 | 180 | 4% | 2% | -52% | -88% | -88% |
| DOWN (bought NO) | 42970 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6897 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7738 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12346 | 44 | 4% | 2% | -51% | -89% | -89% |
| 0.2–0.5% | 16574 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7490 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20377 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 20889 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,363 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 12:44:29 PM | BRENT | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:13 PM | NEAR | UP | 46 sec | -0.240% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:13 PM | USDJPY | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:13 PM | EURUSD | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:44:13 PM | ZEC | DOWN | 46 sec | +0.113% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:43:57 PM | GBPUSD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:43:41 PM | WTI | UP | 78 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:43:41 PM | 2YRRATE | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:43:41 PM | PALLADIUM | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:43:25 PM | BTC | DOWN | 1.6 min | +0.199% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:43:25 PM | HYPE | DOWN | 1.6 min | +0.186% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:43:09 PM | SOL | DOWN | 1.9 min | +0.215% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:43:09 PM | DOGE | DOWN | 1.9 min | +0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:43:09 PM | ETH | DOWN | 1.9 min | +0.197% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:42:35 PM | BNB | DOWN | 2.4 min | +0.105% | 0¢ | ❌ Lost | $0.00 |
| 12/21 12:42:35 PM | XRP | DOWN | 2.4 min | +0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:42:17 PM | AUDUSD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:41:45 PM | USDCAD | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:40:38 PM | NATGAS | UP | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:40:22 PM | 5YRRATE | UP | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:39:47 PM | 30YRRATE | UP | 5.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 12:39:31 PM | 10YRRATE | UP | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:39:16 PM | SILVER | DOWN | 5.7 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/21 12:38:43 PM | GOLD | DOWN | 6.3 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/21 12:29:25 PM | WTI | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:29:25 PM | 5YRRATE | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:29:25 PM | PALLADIUM | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:29:09 PM | BRENT | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:28:53 PM | HYPE | DOWN | 67 sec | +0.202% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 12:28:38 PM | BTC | UP | 81 sec | -0.160% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
