# 15-Minute 1¢ Study

*Updated Sun Dec 20, 8:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6108 finished bets | 1% | $194.00 | +29% | +3.18¢ | $90.95 / $103.05 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5818 | $112.40 | +18% |
| Volatility model ≥ 2%, hold to the close | 11475 | -$28.85 | -2% |
| Momentum model ≥ 2%, hold to the close | 9546 | -$55.45 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85782 | 85701 | 323 (0%) | 1.07% | -$5,807.45 (-56%) | Hold to the close: -$5,807.45 (-56%) |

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
| Volatility model | 50310 | 4.5% | 0.4% (206) | -644% | ❌ Worse |
| Momentum model | 50310 | 4.4% | 0.4% (206) | -668% | ❌ Worse |
| Mean-reversion model | 50310 | 7.9% | 0.4% (206) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50310 | 206 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11475 | 95 | -2% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6108 | 61 | +29% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3541 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9546 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5818 | 52 | +18% | -74% | -75% | -71% |
| Momentum model ≥ 10% | 3784 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20751 | 134 | -29% | -81% | -82% | -79% |
| Mean-reversion model ≥ 5% | 14461 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9555 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50567 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20194 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14940 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85701 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 323 | 0% | -$5,807.45 | -56% | — |
| Sell at 2¢ | 3622 | 4% | -$9,009.73 | -87% | 47 sec |
| Sell at 3¢ | 2424 | 3% | -$9,006.09 | -87% | 49 sec |
| Sell at 5¢ | 1625 | 2% | -$8,867.20 | -86% | 63 sec |
| Sell at 10¢ | 974 | 1% | -$8,549.51 | -83% | 65 sec |
| Sell at 25¢ | 530 | 1% | -$7,889.15 | -76% | 80 sec |
| Sell at 50¢ | 336 | 0% | -$7,109.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4858 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 28002 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20904 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31923 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5650 | 21 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5648 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5632 | 25 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5629 | 22 | 5% | 2% | -49% | -87% | -87% |
| DOGE | 5628 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5623 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5596 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5584 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5577 | 22 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2935 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2926 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2869 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2608 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2560 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2530 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2468 | 7 | 2% | 1% | -74% | -81% | -81% |
| USDJPY | 2456 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2445 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2373 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2068 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1948 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1570 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 369 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43355 | 176 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42346 | 147 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6837 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7658 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12203 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16363 | 76 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7446 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23609 | 66 | 4% | 2% | -68% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,411 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 8:14:45 PM | USDJPY | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:14:29 PM | COPPER | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:14:13 PM | USDCAD | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:13:55 PM | AUDUSD | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:13:55 PM | GOLD | UP | 64 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:13:55 PM | SILVER | UP | 64 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:13:55 PM | ZEC | DOWN | 64 sec | +0.274% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:13:39 PM | NEAR | DOWN | 80 sec | +0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:49 PM | BTC | DOWN | 2.2 min | +0.232% | 2¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:17 PM | XRP | DOWN | 2.7 min | +0.287% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:17 PM | DOGE | DOWN | 2.7 min | +0.269% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:01 PM | WTI | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:01 PM | SOL | DOWN | 3.0 min | +0.424% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:01 PM | BRENT | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:01 PM | BNB | DOWN | 3.0 min | +0.173% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:12:01 PM | ETH | DOWN | 3.0 min | +0.513% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:12:01 PM | HYPE | DOWN | 3.0 min | +0.709% | 0¢ | ❌ Lost | $0.00 |
| 12/20 7:59:47 PM | AUDUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:59:47 PM | BRENT | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:59:31 PM | GOLD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:59:31 PM | NEAR | DOWN | 28 sec | +0.065% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:59:15 PM | EURUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:58:10 PM | SOL | UP | 1.8 min | -0.274% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:58:10 PM | PLATINUM | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:57:54 PM | HYPE | UP | 2.1 min | -0.450% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:57:06 PM | USDJPY | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:56:50 PM | SILVER | DOWN | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:56:18 PM | XRP | UP | 3.7 min | -0.417% | 2¢ | ❌ Lost | -$0.15 |
| 12/20 7:56:18 PM | DOGE | UP | 3.7 min | -0.459% | 5¢ | ❌ Lost | -$0.15 |
| 12/20 7:56:18 PM | BTC | UP | 3.7 min | -0.611% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
