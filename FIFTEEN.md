# 15-Minute 1¢ Study

*Updated Sun Dec 20, 5:35 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6100 finished bets | 1% | $194.60 | +30% | +3.19¢ | $91.40 / $103.20 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5806 | $113.45 | +18% |
| Volatility model ≥ 2%, hold to the close | 11455 | -$26.75 | -2% |
| Momentum model ≥ 2%, hold to the close | 9526 | -$53.35 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85579 | 85498 | 322 (0%) | 1.07% | -$5,797.15 (-56%) | Hold to the close: -$5,797.15 (-56%) |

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
| Volatility model | 50212 | 4.5% | 0.4% (206) | -644% | ❌ Worse |
| Momentum model | 50212 | 4.4% | 0.4% (206) | -667% | ❌ Worse |
| Mean-reversion model | 50212 | 7.9% | 0.4% (206) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50212 | 206 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11455 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6100 | 61 | +30% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3534 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9526 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5806 | 52 | +18% | -75% | -74% | -71% |
| Momentum model ≥ 10% | 3778 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20714 | 134 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14435 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9537 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50468 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20131 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14899 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85498 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 322 | 0% | -$5,797.15 | -56% | — |
| Sell at 2¢ | 3612 | 4% | -$8,988.03 | -87% | 47 sec |
| Sell at 3¢ | 2420 | 3% | -$8,983.35 | -87% | 49 sec |
| Sell at 5¢ | 1622 | 2% | -$8,844.85 | -86% | 63 sec |
| Sell at 10¢ | 972 | 1% | -$8,527.83 | -83% | 65 sec |
| Sell at 25¢ | 529 | 1% | -$7,868.16 | -76% | 80 sec |
| Sell at 50¢ | 336 | 0% | -$7,099.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4850 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27923 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20860 | 74 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31851 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5639 | 21 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5637 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5621 | 25 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5618 | 22 | 5% | 2% | -49% | -87% | -87% |
| DOGE | 5617 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5612 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5585 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5573 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5566 | 22 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2926 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2919 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2863 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2600 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2553 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2525 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2460 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2447 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2437 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2366 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2059 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1941 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1560 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 365 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43233 | 176 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42265 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6827 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7648 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12188 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16313 | 76 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7433 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20787 | 101 | 4% | 2% | -42% | -85% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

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
| 12/20 5:29:54 PM | BRENT | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:38 PM | DOGE | UP | 21 sec | -0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:29:38 PM | USDJPY | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:38 PM | GBPUSD | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:22 PM | WTI | DOWN | 37 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:22 PM | ZEC | DOWN | 37 sec | +0.036% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:22 PM | BTC | DOWN | 37 sec | +0.075% | 5¢ | ❌ Lost | $0.00 |
| 12/20 5:29:22 PM | SOL | DOWN | 37 sec | +0.124% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:06 PM | BNB | DOWN | 54 sec | -0.009% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:29:06 PM | NATGAS | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:28:48 PM | XRP | DOWN | 72 sec | +0.103% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:28:32 PM | HYPE | DOWN | 88 sec | +0.227% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:28:32 PM | EURUSD | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:28:32 PM | ETH | UP | 88 sec | -0.162% | 16¢ | ❌ Lost | -$0.15 |
| 12/20 5:28:16 PM | PLATINUM | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:28:01 PM | PALLADIUM | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:28:01 PM | COPPER | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:27:45 PM | NEAR | DOWN | 2.2 min | +0.297% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:26:36 PM | SILVER | DOWN | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:26:36 PM | USDCAD | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:25:49 PM | AUDUSD | DOWN | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:23:50 PM | GOLD | DOWN | 6.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:14:38 PM | WTI | DOWN | 22 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:14:38 PM | PALLADIUM | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:14:38 PM | BRENT | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:14:14 PM | SILVER | UP | 46 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:12:55 PM | BTC | UP | 2.1 min | -0.402% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:12:39 PM | COPPER | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:12:23 PM | DOGE | UP | 2.6 min | -0.303% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:12:23 PM | ZEC | UP | 2.6 min | -0.474% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
