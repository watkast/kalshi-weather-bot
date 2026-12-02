# 15-Minute 1¢ Study

*Updated Wed Dec 2, 1:03 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5283 finished bets | 1% | $211.60 | +37% | +4.01¢ | $92.60 / $119.00 |

*Expect about **81 buys a day** (~$12.18/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5001 | $100.20 | +19% |
| Volatility model ≥ 2%, hold to the close | 9832 | $8.55 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5283 | -$47.15 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72272 | 72235 | 267 (0%) | 1.07% | -$4,995.90 (-57%) | Hold to the close: -$4,995.90 (-57%) |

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
| Volatility model | 42696 | 4.6% | 0.4% (172) | -665% | ❌ Worse |
| Momentum model | 42696 | 4.5% | 0.4% (172) | -688% | ❌ Worse |
| Mean-reversion model | 42696 | 7.9% | 0.4% (172) | -808% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42696 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9832 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5283 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3067 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8181 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5001 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3270 | 30 | +33% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17500 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12205 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8098 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42908 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17184 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12143 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72235 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$4,995.90 | -57% | — |
| Sell at 2¢ | 2970 | 4% | -$7,639.70 | -87% | 47 sec |
| Sell at 3¢ | 2003 | 3% | -$7,630.73 | -87% | 49 sec |
| Sell at 5¢ | 1352 | 2% | -$7,505.10 | -86% | 63 sec |
| Sell at 10¢ | 828 | 1% | -$7,215.22 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,652.33 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,019.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3799 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23408 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17927 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27088 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4805 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4788 | 16 | 4% | 2% | -57% | -89% | -88% |
| SOL | 4782 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4774 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4774 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4767 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4744 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4739 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4735 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2529 | 9 | 5% | 2% | -56% | -83% | -84% |
| WTI | 2517 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2475 | 10 | 5% | 2% | -51% | -83% | -84% |
| PLATINUM | 2241 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2200 | 7 | 2% | 1% | -70% | -91% | -91% |
| GBPUSD | 2139 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2123 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2101 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2076 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2032 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1682 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1569 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1191 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 577 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 542 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 534 | 4 | 4% | 2% | -30% | -59% | -58% |
| 5YRRATE | 527 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 111 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36712 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35523 | 128 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6203 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6816 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10648 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13535 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5691 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17519 | 54 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,157 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/2 12:59:59 AM | BRENT | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:59:59 AM | WTI | UP | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/2 12:59:23 AM | XRP | UP | 37 sec | -0.063% | 0¢ | ❌ Lost | $0.00 |
| 12/2 12:59:23 AM | GOLD | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:59:23 AM | SILVER | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:59:07 AM | PLATINUM | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:59:07 AM | COPPER | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:52 AM | DOGE | UP | 67 sec | -0.171% | 0¢ | ❌ Lost | $0.00 |
| 12/2 12:58:52 AM | EURUSD | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:34 AM | USDJPY | DOWN | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:34 AM | ZEC | UP | 86 sec | -0.318% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:18 AM | 2YRRATE | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:18 AM | PALLADIUM | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:18 AM | AUDUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:02 AM | USDCAD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:58:02 AM | NEAR | DOWN | 2.0 min | +0.113% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:57:11 AM | BNB | DOWN | 2.8 min | +0.162% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:56:55 AM | SOL | DOWN | 3.1 min | +0.251% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:55:48 AM | HYPE | DOWN | 4.2 min | +0.403% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:55:32 AM | 5YRRATE | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:55:32 AM | 10YRRATE | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:55:32 AM | 30YRRATE | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:55:10 AM | NATGAS | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:55:10 AM | BTC | DOWN | 4.8 min | +0.315% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:54:38 AM | ETH | DOWN | 5.3 min | +0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 12:44:10 AM | NATGAS | DOWN | 49 sec | — | 15¢ | ✅ Won | $13.85 |
| 12/2 12:43:54 AM | USDCAD | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:43:35 AM | PLATINUM | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 12:43:03 AM | SOL | DOWN | 1.9 min | +0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/2 12:43:03 AM | BTC | DOWN | 1.9 min | +0.148% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
