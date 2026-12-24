# 15-Minute 1¢ Study

*Updated Wed Dec 23, 7:47 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6305 finished bets | 1% | $173.00 | +25% | +2.74¢ | $81.50 / $91.50 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5987 | $95.60 | +15% |
| Volatility model ≥ 2%, hold to the close | 11856 | -$45.85 | -3% |
| Momentum model ≥ 2%, hold to the close | 9838 | -$87.85 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89895 | 89806 | 339 (0%) | 1.07% | -$6,091.80 (-56%) | Hold to the close: -$6,091.80 (-56%) |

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
| Volatility model | 52126 | 4.5% | 0.4% (216) | -635% | ❌ Worse |
| Momentum model | 52126 | 4.4% | 0.4% (216) | -660% | ❌ Worse |
| Mean-reversion model | 52126 | 7.9% | 0.4% (216) | -776% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52126 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11856 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6305 | 61 | +25% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3647 | 38 | +56% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9838 | 73 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5987 | 52 | +15% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3889 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21524 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14997 | 116 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9901 | 84 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52383 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21387 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16036 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89806 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 339 | 0% | -$6,091.80 | -56% | — |
| Sell at 2¢ | 3829 | 4% | -$9,436.26 | -87% | 47 sec |
| Sell at 3¢ | 2561 | 3% | -$9,433.01 | -87% | 49 sec |
| Sell at 5¢ | 1702 | 2% | -$9,297.50 | -86% | 63 sec |
| Sell at 10¢ | 1015 | 1% | -$8,948.15 | -83% | 65 sec |
| Sell at 25¢ | 552 | 1% | -$8,254.68 | -76% | 80 sec |
| Sell at 50¢ | 351 | 0% | -$7,446.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5135 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29401 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21823 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33432 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5855 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5846 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5838 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5832 | 24 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5829 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5825 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5791 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5788 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5779 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3091 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3086 | 11 | 4% | 1% | -55% | -78% | -80% |
| SILVER | 3024 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2760 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2702 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2669 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2608 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2604 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2580 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2518 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2217 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2084 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1720 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 783 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 464 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45411 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44395 | 154 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7007 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7872 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12649 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17024 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7771 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24498 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,346 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 7:44:43 PM | PALLADIUM | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:43 PM | WTI | UP | 17 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:44:26 PM | XRP | DOWN | 34 sec | +0.168% | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:44:15 PM | BTC | UP | 45 sec | -0.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | BNB | UP | 45 sec | -0.101% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | USDMXN | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | NEAR | UP | 45 sec | -0.236% | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:44:15 PM | BRENT | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | AUDUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | ETH | UP | 45 sec | -0.135% | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:44:15 PM | GBPUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | USDJPY | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | PLATINUM | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | DOGE | DOWN | 45 sec | +0.127% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:44:15 PM | EURUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:41:24 PM | USDCAD | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:40:56 PM | ZEC | UP | 4.1 min | -0.679% | 1¢ | ❌ Lost | $0.00 |
| 12/23 7:40:56 PM | HYPE | UP | 4.1 min | -0.452% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:49 PM | SILVER | DOWN | 11 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:49 PM | HYPE | DOWN | 11 sec | -0.037% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:34 PM | PALLADIUM | DOWN | 25 sec | — | 51¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:34 PM | USDJPY | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:34 PM | PLATINUM | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:00 PM | GOLD | DOWN | 59 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:44 PM | ZEC | UP | 75 sec | -0.263% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:28 PM | BTC | UP | 1.5 min | -0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:28 PM | USDMXN | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:27:39 PM | NATGAS | DOWN | 2.3 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/23 7:26:45 PM | NEAR | UP | 3.2 min | -0.434% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:26:29 PM | SOL | UP | 3.5 min | -0.288% | 4¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
