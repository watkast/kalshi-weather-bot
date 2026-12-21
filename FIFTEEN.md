# 15-Minute 1¢ Study

*Updated Sun Dec 20, 9:56 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6113 finished bets | 1% | $193.55 | +29% | +3.17¢ | $90.95 / $102.60 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5822 | $112.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 11485 | -$29.90 | -2% |
| Momentum model ≥ 2%, hold to the close | 9553 | -$56.05 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85907 | 85822 | 324 (0%) | 1.07% | -$5,807.55 (-56%) | Hold to the close: -$5,807.55 (-56%) |

*In play or awaiting result: 10. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 50364 | 4.5% | 0.4% (207) | -643% | ❌ Worse |
| Momentum model | 50364 | 4.4% | 0.4% (207) | -667% | ❌ Worse |
| Mean-reversion model | 50364 | 7.9% | 0.4% (207) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50364 | 207 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11485 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6113 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3545 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9553 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5822 | 52 | +18% | -74% | -75% | -71% |
| Momentum model ≥ 10% | 3788 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20772 | 134 | -29% | -81% | -82% | -79% |
| Mean-reversion model ≥ 5% | 14472 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9561 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50621 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20238 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14963 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85822 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 324 | 0% | -$5,807.55 | -56% | — |
| Sell at 2¢ | 3627 | 4% | -$9,022.53 | -87% | 47 sec |
| Sell at 3¢ | 2428 | 3% | -$9,018.63 | -87% | 49 sec |
| Sell at 5¢ | 1628 | 2% | -$8,879.35 | -86% | 63 sec |
| Sell at 10¢ | 976 | 1% | -$8,560.99 | -83% | 65 sec |
| Sell at 25¢ | 531 | 1% | -$7,899.94 | -76% | 80 sec |
| Sell at 50¢ | 337 | 0% | -$7,116.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4861 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 28044 | 145 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20926 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31977 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5657 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5654 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5638 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5634 | 18 | 5% | 2% | -58% | -86% | -86% |
| SOL | 5634 | 22 | 5% | 2% | -49% | -87% | -87% |
| BNB | 5629 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5602 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5590 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5583 | 22 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2941 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2932 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2875 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2613 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2564 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2533 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2474 | 7 | 2% | 1% | -74% | -81% | -81% |
| USDJPY | 2461 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2451 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2377 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2071 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1954 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1575 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 371 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43411 | 177 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42411 | 147 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6849 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7663 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12217 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16383 | 77 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7449 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23730 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,408 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 9:55:46 PM | EURUSD | UP | 4.2 min | — | — | In play | — |
| 12/20 9:55:46 PM | USDCAD | DOWN | 4.2 min | — | — | In play | — |
| 12/20 9:55:14 PM | GBPUSD | UP | 4.8 min | — | — | In play | — |
| 12/20 9:54:08 PM | NEAR | UP | 5.9 min | -0.709% | — | In play | — |
| 12/20 9:44:55 PM | DOGE | UP | 4 sec | -0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:44:55 PM | USDJPY | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:44:55 PM | NATGAS | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:44:55 PM | HYPE | DOWN | 4 sec | +0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:44:39 PM | SOL | UP | 20 sec | -0.047% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:44:21 PM | NEAR | UP | 38 sec | -0.189% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:44:21 PM | BNB | DOWN | 38 sec | +0.020% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:44:21 PM | BTC | DOWN | 38 sec | +0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:44:21 PM | XRP | UP | 38 sec | -0.117% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:43:01 PM | AUDUSD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:42:08 PM | USDMXN | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:42:08 PM | ZEC | UP | 2.9 min | -0.329% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:42:08 PM | USDCAD | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:41:52 PM | PALLADIUM | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:41:36 PM | WTI | DOWN | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:41:36 PM | HYPE | UP | 3.4 min | -0.483% | 100¢ | ✅ Won | $13.85 |
| 12/20 9:41:20 PM | ETH | UP | 3.7 min | -0.245% | 10¢ | ❌ Lost | -$0.15 |
| 12/20 9:41:20 PM | BRENT | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:41:00 PM | PLATINUM | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:40:44 PM | EURUSD | DOWN | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:40:44 PM | GBPUSD | DOWN | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:40:28 PM | COPPER | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:39:54 PM | SILVER | DOWN | 5.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:39:38 PM | GOLD | DOWN | 5.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:29:57 PM | PALLADIUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:29:57 PM | PLATINUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
