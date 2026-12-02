# 15-Minute 1¢ Study

*Updated Wed Dec 2, 12:10 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5281 finished bets | 1% | $211.90 | +37% | +4.01¢ | $92.75 / $119.15 |

*Expect about **81 buys a day** (~$12.19/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4999 | $100.50 | +19% |
| Volatility model ≥ 2%, hold to the close | 9826 | $9.45 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5281 | -$46.85 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72201 | 72155 | 266 (0%) | 1.07% | -$4,999.10 (-57%) | Hold to the close: -$4,999.10 (-57%) |

*In play or awaiting result: 15. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 42660 | 4.6% | 0.4% (172) | -665% | ❌ Worse |
| Momentum model | 42660 | 4.5% | 0.4% (172) | -688% | ❌ Worse |
| Mean-reversion model | 42660 | 7.9% | 0.4% (172) | -808% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42660 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9826 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5281 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3065 | 34 | +66% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8176 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4999 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3269 | 30 | +33% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17489 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12199 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8094 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42872 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17163 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12120 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72155 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 266 | 0% | -$4,999.10 | -57% | — |
| Sell at 2¢ | 2967 | 4% | -$7,629.68 | -87% | 47 sec |
| Sell at 3¢ | 2000 | 3% | -$7,621.10 | -87% | 49 sec |
| Sell at 5¢ | 1350 | 2% | -$7,495.60 | -86% | 63 sec |
| Sell at 10¢ | 826 | 1% | -$7,207.04 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,655.53 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,022.60 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3792 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23378 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17906 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27066 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4801 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4784 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4778 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4770 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4770 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4763 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4740 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4735 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4731 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2528 | 9 | 5% | 2% | -56% | -83% | -84% |
| WTI | 2514 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2473 | 10 | 5% | 2% | -51% | -83% | -84% |
| PLATINUM | 2238 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2197 | 7 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2138 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2121 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2097 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2073 | 10 | 3% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2028 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1678 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1565 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1188 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 576 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 541 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 533 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 526 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 108 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36683 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35472 | 127 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6200 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6812 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10635 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13519 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5691 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17439 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,160 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/2 12:10:44 AM | COPPER | UP | 4.2 min | — | — | In play | — |
| 12/2 12:10:12 AM | EURUSD | DOWN | 4.8 min | — | — | In play | — |
| 12/2 12:10:12 AM | BTC | UP | 4.8 min | -0.328% | — | In play | — |
| 12/2 12:09:53 AM | BNB | UP | 5.1 min | -0.377% | — | In play | — |
| 12/2 12:09:53 AM | ETH | UP | 5.1 min | -0.337% | — | In play | — |
| 12/2 12:09:53 AM | XRP | UP | 5.1 min | -0.317% | — | In play | — |
| 12/2 12:09:21 AM | PLATINUM | UP | 5.6 min | — | — | In play | — |
| 12/2 12:09:05 AM | PALLADIUM | UP | 5.9 min | — | — | In play | — |
| 12/2 12:07:38 AM | SILVER | UP | 7.4 min | — | — | In play | — |
| 12/1 11:59:54 PM | WTI | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:59:54 PM | SILVER | UP | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/1 11:59:38 PM | ZEC | UP | 22 sec | -0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/1 11:59:38 PM | SOL | DOWN | 22 sec | +0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/1 11:59:38 PM | BRENT | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:59:38 PM | AUDUSD | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:59:17 PM | GBPUSD | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:59:17 PM | DOGE | DOWN | 43 sec | +0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 11:59:01 PM | PALLADIUM | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:58:45 PM | USDCAD | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:58:45 PM | BTC | UP | 75 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/1 11:58:45 PM | ETH | UP | 75 sec | -0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 11:58:45 PM | XRP | DOWN | 75 sec | +0.085% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 11:58:12 PM | USDJPY | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:57:56 PM | BNB | UP | 2.0 min | -0.204% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 11:57:56 PM | GOLD | UP | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 11:57:56 PM | NEAR | UP | 2.0 min | -0.412% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 11:57:56 PM | PLATINUM | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:57:56 PM | COPPER | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 11:44:56 PM | DOGE | UP | 4 sec | -0.047% | 0¢ | ❌ Lost | $0.00 |
| 12/1 11:44:56 PM | AUDUSD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
