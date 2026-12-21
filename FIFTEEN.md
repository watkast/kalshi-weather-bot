# 15-Minute 1¢ Study

*Updated Sun Dec 20, 6:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6101 finished bets | 1% | $194.45 | +29% | +3.19¢ | $91.40 / $103.05 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5807 | $113.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 11457 | -$27.05 | -2% |
| Momentum model ≥ 2%, hold to the close | 9529 | -$53.80 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85633 | 85552 | 322 (0%) | 1.07% | -$5,803.75 (-56%) | Hold to the close: -$5,803.75 (-56%) |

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
| Volatility model | 50239 | 4.5% | 0.4% (206) | -644% | ❌ Worse |
| Momentum model | 50239 | 4.4% | 0.4% (206) | -667% | ❌ Worse |
| Mean-reversion model | 50239 | 7.9% | 0.4% (206) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50239 | 206 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11457 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6101 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3535 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9529 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5807 | 52 | +18% | -75% | -74% | -71% |
| Momentum model ≥ 10% | 3779 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20722 | 134 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14438 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9538 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50495 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20145 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14912 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85552 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 322 | 0% | -$5,803.75 | -56% | — |
| Sell at 2¢ | 3613 | 4% | -$8,994.37 | -87% | 47 sec |
| Sell at 3¢ | 2420 | 3% | -$8,989.95 | -87% | 49 sec |
| Sell at 5¢ | 1622 | 2% | -$8,851.45 | -86% | 63 sec |
| Sell at 10¢ | 972 | 1% | -$8,534.43 | -83% | 65 sec |
| Sell at 25¢ | 529 | 1% | -$7,874.76 | -76% | 80 sec |
| Sell at 50¢ | 336 | 0% | -$7,105.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4850 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27948 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20872 | 74 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31868 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5642 | 21 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5640 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5624 | 25 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5621 | 22 | 5% | 2% | -49% | -87% | -87% |
| DOGE | 5620 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5615 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5588 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5576 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5569 | 22 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2929 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2920 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2864 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2601 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2555 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2527 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2461 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2450 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2439 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2368 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2060 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1944 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1563 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 367 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43275 | 176 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42277 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6828 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7649 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12192 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16332 | 76 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7435 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23460 | 65 | 4% | 2% | -68% | -90% | -89% |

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
| 12/20 6:14:28 PM | NEAR | UP | 31 sec | +0.013% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:14:28 PM | SOL | UP | 31 sec | -0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:14:08 PM | HYPE | UP | 52 sec | -0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 6:14:08 PM | USDMXN | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:14:08 PM | COPPER | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:14:08 PM | DOGE | UP | 52 sec | -0.200% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:13:52 PM | BTC | UP | 68 sec | -0.196% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:13:52 PM | USDJPY | DOWN | 68 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/20 6:13:36 PM | USDCAD | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:13:36 PM | GBPUSD | UP | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:13:21 PM | BNB | UP | 1.6 min | -0.250% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:13:05 PM | XRP | UP | 1.9 min | -0.234% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:13:05 PM | BRENT | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:13:05 PM | EURUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:12:33 PM | ZEC | UP | 2.4 min | -0.475% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 6:12:17 PM | NATGAS | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:12:17 PM | WTI | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 6:12:17 PM | ETH | UP | 2.7 min | -0.332% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 6:11:12 PM | PALLADIUM | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 6:10:37 PM | GOLD | UP | 4.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:59:53 PM | USDMXN | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:59:53 PM | AUDUSD | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:59:38 PM | USDCAD | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:59:22 PM | BRENT | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:59:22 PM | WTI | UP | 37 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:59:06 PM | HYPE | UP | 53 sec | -0.146% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:59:06 PM | USDJPY | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:58:50 PM | NEAR | UP | 69 sec | -0.412% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:58:50 PM | ZEC | UP | 69 sec | -0.263% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:57:26 PM | XRP | UP | 2.5 min | -0.233% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
