# 15-Minute 1¢ Study

*Updated Sun Dec 20, 10:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6114 finished bets | 1% | $193.40 | +29% | +3.16¢ | $90.95 / $102.45 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5823 | $111.95 | +18% |
| Volatility model ≥ 2%, hold to the close | 11489 | -$30.35 | -2% |
| Momentum model ≥ 2%, hold to the close | 9555 | -$56.35 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85979 | 85898 | 324 (0%) | 1.07% | -$5,817.15 (-56%) | Hold to the close: -$5,817.15 (-56%) |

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
| Volatility model | 50399 | 4.5% | 0.4% (207) | -643% | ❌ Worse |
| Momentum model | 50399 | 4.4% | 0.4% (207) | -667% | ❌ Worse |
| Mean-reversion model | 50399 | 7.9% | 0.4% (207) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50399 | 207 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11489 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6114 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3546 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9555 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5823 | 52 | +18% | -74% | -75% | -71% |
| Momentum model ≥ 10% | 3789 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20783 | 134 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14480 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9566 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50656 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20262 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14980 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85898 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 324 | 0% | -$5,817.15 | -56% | — |
| Sell at 2¢ | 3633 | 4% | -$9,030.57 | -87% | 47 sec |
| Sell at 3¢ | 2431 | 3% | -$9,027.06 | -87% | 49 sec |
| Sell at 5¢ | 1630 | 2% | -$8,887.65 | -86% | 63 sec |
| Sell at 10¢ | 978 | 1% | -$8,567.97 | -83% | 65 sec |
| Sell at 25¢ | 532 | 1% | -$7,906.23 | -76% | 80 sec |
| Sell at 50¢ | 338 | 0% | -$7,119.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4865 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 28068 | 145 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20941 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32010 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5661 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5658 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5642 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5638 | 18 | 5% | 2% | -58% | -86% | -86% |
| SOL | 5638 | 22 | 5% | 2% | -49% | -87% | -87% |
| BNB | 5633 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5606 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5593 | 28 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5587 | 22 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2944 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2935 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2878 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2616 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2568 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2537 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2477 | 7 | 2% | 1% | -74% | -81% | -81% |
| USDJPY | 2464 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2454 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2381 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2074 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1957 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1577 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 371 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43464 | 177 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42434 | 147 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6855 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7670 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12226 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16393 | 77 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7452 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23806 | 67 | 4% | 2% | -67% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,410 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 10:44:47 PM | NATGAS | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:44:47 PM | BNB | UP | 12 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/20 10:44:47 PM | DOGE | UP | 12 sec | -0.058% | 0¢ | ❌ Lost | $0.00 |
| 12/20 10:44:27 PM | SOL | DOWN | 33 sec | +0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/20 10:44:27 PM | COPPER | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:44:27 PM | GBPUSD | DOWN | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:44:11 PM | ETH | DOWN | 49 sec | +0.085% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:44:11 PM | USDCAD | UP | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:43:55 PM | NEAR | DOWN | 65 sec | +0.200% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:43:40 PM | EURUSD | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:43:22 PM | HYPE | DOWN | 1.6 min | +0.183% | 0¢ | ❌ Lost | $0.00 |
| 12/20 10:43:06 PM | XRP | UP | 1.9 min | -0.104% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:42:11 PM | PLATINUM | UP | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:41:55 PM | ZEC | UP | 3.1 min | -0.356% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:41:23 PM | GOLD | UP | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:40:29 PM | WTI | UP | 4.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:40:13 PM | PALLADIUM | UP | 4.8 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/20 10:40:13 PM | BRENT | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:38:31 PM | SILVER | UP | 6.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:49 PM | AUDUSD | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:49 PM | GBPUSD | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:34 PM | ETH | DOWN | 26 sec | +0.015% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:34 PM | DOGE | DOWN | 26 sec | +0.046% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:18 PM | NATGAS | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:18 PM | EURUSD | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:18 PM | NEAR | UP | 42 sec | -0.260% | 0¢ | ❌ Lost | $0.00 |
| 12/20 10:29:18 PM | ZEC | UP | 42 sec | -0.217% | 0¢ | ❌ Lost | $0.00 |
| 12/20 10:29:18 PM | BTC | UP | 42 sec | -0.097% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:18 PM | XRP | UP | 42 sec | -0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 10:29:18 PM | USDJPY | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
