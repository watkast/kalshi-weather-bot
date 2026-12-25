# 15-Minute 1¢ Study

*Updated Thu Dec 24, 11:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6362 finished bets | 1% | $180.85 | +26% | +2.84¢ | $92.35 / $88.50 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6047 | $103.45 | +16% |
| Volatility model ≥ 2%, hold to the close | 11990 | -$47.90 | -3% |
| Momentum model ≥ 2%, hold to the close | 9928 | -$83.60 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90992 | 90903 | 342 (0%) | 1.07% | -$6,174.45 (-56%) | Hold to the close: -$6,174.45 (-56%) |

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
| Volatility model | 52767 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 52767 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 52767 | 7.9% | 0.4% (217) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52767 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11990 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6362 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3687 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9928 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6047 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3929 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21773 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15180 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10019 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53025 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21634 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90903 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,174.45 | -56% | — |
| Sell at 2¢ | 3875 | 4% | -$9,520.95 | -87% | 47 sec |
| Sell at 3¢ | 2587 | 3% | -$9,519.52 | -87% | 49 sec |
| Sell at 5¢ | 1717 | 2% | -$9,384.40 | -86% | 63 sec |
| Sell at 10¢ | 1021 | 1% | -$9,036.94 | -82% | 65 sec |
| Sell at 25¢ | 555 | 1% | -$8,341.40 | -76% | 80 sec |
| Sell at 50¢ | 353 | 0% | -$7,529.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5207 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29734 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22089 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33858 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5923 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5920 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5910 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5904 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5899 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5898 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5862 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5859 | 30 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 5850 | 23 | 5% | 2% | -47% | -86% | -87% |
| WTI | 3138 | 11 | 4% | 2% | -56% | -78% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2617 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1762 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45948 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 44955 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7080 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7969 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12803 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17261 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7851 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24858 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,370 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 11:14:29 PM | DOGE | UP | 30 sec | -0.040% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:29 PM | SOL | DOWN | 30 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:14:13 PM | ETH | DOWN | 46 sec | +0.069% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:13 PM | HYPE | DOWN | 46 sec | +0.165% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:14:13 PM | XRP | DOWN | 46 sec | +0.073% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:57 PM | NEAR | UP | 63 sec | -0.189% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:57 PM | ZEC | DOWN | 63 sec | +0.484% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:12:59 PM | BNB | DOWN | 2.0 min | +0.107% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:12:06 PM | BRENT | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:12:06 PM | BTC | DOWN | 2.9 min | +0.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:12:06 PM | NATGAS | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:59:53 PM | SOL | DOWN | 6 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:59:53 PM | WTI | DOWN | 6 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:59:53 PM | ZEC | DOWN | 6 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:59:26 PM | DOGE | UP | 34 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:59:26 PM | HYPE | DOWN | 34 sec | +0.051% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:59:26 PM | NATGAS | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 10:58:54 PM | BNB | UP | 66 sec | -0.083% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:58:36 PM | NEAR | UP | 83 sec | -0.180% | 0¢ | ❌ Lost | $0.00 |
| 12/24 10:57:54 PM | ETH | UP | 2.1 min | -0.144% | 1¢ | ❌ Lost | $0.00 |
| 12/24 10:57:38 PM | BTC | UP | 2.4 min | -0.184% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 9:14:54 PM | BRENT | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 9:14:35 PM | ETH | DOWN | 24 sec | +0.031% | 0¢ | ❌ Lost | $0.00 |
| 12/24 9:14:35 PM | NEAR | UP | 24 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/24 9:14:19 PM | XRP | UP | 40 sec | -0.099% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 9:14:19 PM | ZEC | UP | 40 sec | -0.322% | 0¢ | ❌ Lost | $0.00 |
| 12/24 9:14:03 PM | NATGAS | UP | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 9:13:47 PM | SOL | UP | 73 sec | -0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 9:12:56 PM | BNB | UP | 2.0 min | -0.180% | 2¢ | ❌ Lost | -$0.15 |
| 12/24 9:12:56 PM | BTC | UP | 2.0 min | -0.169% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
