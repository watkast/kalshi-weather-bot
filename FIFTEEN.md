# 15-Minute 1¢ Study

*Updated Fri Dec 25, 3:19 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6381 finished bets | 1% | $178.75 | +26% | +2.80¢ | $91.75 / $87.00 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6063 | $101.65 | +16% |
| Volatility model ≥ 2%, hold to the close | 12026 | -$52.10 | -4% |
| Momentum model ≥ 2%, hold to the close | 9952 | -$86.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91159 | 91070 | 342 (0%) | 1.07% | -$6,192.15 (-56%) | Hold to the close: -$6,192.15 (-56%) |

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
| Volatility model | 52908 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 52908 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 52908 | 7.9% | 0.4% (217) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52908 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12026 | 98 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6381 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3697 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9952 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6063 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3941 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21831 | 143 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15223 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10047 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53166 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21660 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91070 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,192.15 | -56% | — |
| Sell at 2¢ | 3888 | 4% | -$9,535.27 | -87% | 47 sec |
| Sell at 3¢ | 2598 | 3% | -$9,532.93 | -87% | 49 sec |
| Sell at 5¢ | 1725 | 2% | -$9,396.90 | -86% | 63 sec |
| Sell at 10¢ | 1025 | 1% | -$9,049.40 | -82% | 66 sec |
| Sell at 25¢ | 557 | 1% | -$8,352.48 | -76% | 80 sec |
| Sell at 50¢ | 354 | 0% | -$7,540.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5221 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29787 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22124 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33923 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5938 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5936 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5926 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5920 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5914 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5913 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5878 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5875 | 30 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 5866 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3149 | 11 | 4% | 2% | -56% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2622 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1772 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46017 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45053 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7094 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7988 | 33 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 12836 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17319 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7868 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22871 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,391 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 3:14:58 AM | SOL | DOWN | 2 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:14:58 AM | BRENT | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 3:14:32 AM | NEAR | UP | 27 sec | -0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:14:32 AM | BNB | DOWN | 27 sec | +0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:14:14 AM | ETH | DOWN | 45 sec | +0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:14:14 AM | BTC | DOWN | 45 sec | +0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:13:56 AM | DOGE | DOWN | 63 sec | +0.177% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 3:13:13 AM | ZEC | UP | 1.8 min | -0.386% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:11:20 AM | XRP | DOWN | 3.6 min | +0.402% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:10:38 AM | HYPE | UP | 4.3 min | -0.560% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:59:21 AM | BTC | DOWN | 38 sec | +0.209% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:58:59 AM | WTI | UP | 60 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:58:59 AM | BNB | DOWN | 60 sec | +0.064% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:57:47 AM | XRP | UP | 2.2 min | -0.316% | 16¢ | ❌ Lost | $0.00 |
| 12/25 2:57:32 AM | ETH | UP | 2.5 min | -0.230% | 3¢ | ❌ Lost | -$0.15 |
| 12/25 2:57:32 AM | DOGE | UP | 2.5 min | -0.242% | 41¢ | ❌ Lost | -$0.15 |
| 12/25 2:57:32 AM | ZEC | UP | 2.5 min | -0.475% | 3¢ | ❌ Lost | -$0.15 |
| 12/25 2:56:26 AM | HYPE | UP | 3.6 min | -0.343% | 5¢ | ❌ Lost | -$0.15 |
| 12/25 2:55:54 AM | NEAR | UP | 4.1 min | -0.598% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:54:23 AM | SOL | UP | 5.6 min | -0.426% | 7¢ | ❌ Lost | -$0.15 |
| 12/25 2:44:57 AM | ZEC | DOWN | 2 sec | +0.058% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:44:55 AM | NATGAS | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:44:51 AM | ETH | DOWN | 8 sec | +0.140% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:44:10 AM | BNB | DOWN | 49 sec | +0.153% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:43:42 AM | BRENT | UP | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:43:20 AM | NEAR | DOWN | 1.6 min | +0.276% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:42:12 AM | DOGE | DOWN | 2.8 min | +0.417% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 2:42:06 AM | SOL | DOWN | 2.9 min | +0.449% | 0¢ | ❌ Lost | $0.00 |
| 12/25 2:42:06 AM | BTC | DOWN | 2.9 min | +0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 2:41:10 AM | XRP | DOWN | 3.8 min | +0.354% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
