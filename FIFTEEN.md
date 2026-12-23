# 15-Minute 1¢ Study

*Updated Tue Dec 22, 11:50 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6249 finished bets | 1% | $179.15 | +27% | +2.87¢ | $83.60 / $95.55 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5930 | $101.75 | +16% |
| Volatility model ≥ 2%, hold to the close | 11740 | -$45.90 | -3% |
| Momentum model ≥ 2%, hold to the close | 9745 | -$76.90 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88738 | 88649 | 337 (0%) | 1.07% | -$5,977.45 (-56%) | Hold to the close: -$5,977.45 (-56%) |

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
| Volatility model | 51595 | 4.5% | 0.4% (215) | -633% | ❌ Worse |
| Momentum model | 51595 | 4.4% | 0.4% (215) | -659% | ❌ Worse |
| Mean-reversion model | 51595 | 7.9% | 0.4% (215) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51595 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11740 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6249 | 61 | +27% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3611 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9745 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5930 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3856 | 34 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21310 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14848 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9805 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51852 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21064 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15733 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88649 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 337 | 0% | -$5,977.45 | -56% | — |
| Sell at 2¢ | 3777 | 4% | -$9,321.43 | -87% | 47 sec |
| Sell at 3¢ | 2528 | 3% | -$9,317.53 | -87% | 49 sec |
| Sell at 5¢ | 1686 | 2% | -$9,179.55 | -86% | 63 sec |
| Sell at 10¢ | 1010 | 1% | -$8,826.35 | -83% | 66 sec |
| Sell at 25¢ | 550 | 1% | -$8,132.95 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,331.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5039 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29051 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21570 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32975 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5796 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5785 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5777 | 26 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5773 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5771 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5768 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5732 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5728 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5722 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3052 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3048 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 2980 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2718 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2664 | 11 | 3% | 2% | -61% | -91% | -91% |
| GBPUSD | 2631 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2569 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2562 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2539 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2479 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2177 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2050 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1679 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 436 | 1 | 1% | 0% | -79% | -77% | -77% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44872 | 183 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43777 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6949 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7808 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12502 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16841 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7692 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24342 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,363 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 11:44:53 PM | PLATINUM | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:53 PM | HYPE | UP | 6 sec | -0.108% | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:44:53 PM | USDJPY | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:37 PM | GOLD | DOWN | 22 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:37 PM | USDCAD | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:37 PM | AUDUSD | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:02 PM | NEAR | UP | 58 sec | -0.298% | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:42:42 PM | XRP | UP | 2.3 min | -0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:42:42 PM | BNB | UP | 2.3 min | -0.193% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:42:42 PM | WTI | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:42:42 PM | BTC | UP | 2.3 min | -0.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:42:26 PM | USDMXN | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:41:39 PM | SOL | UP | 3.3 min | -0.319% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:41:39 PM | ZEC | UP | 3.3 min | -0.745% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:41:23 PM | DOGE | UP | 3.6 min | -0.352% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:41:08 PM | BRENT | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:39:09 PM | ETH | UP | 5.8 min | -0.363% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:28:26 PM | GOLD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:28:26 PM | GBPUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:28:26 PM | PALLADIUM | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:28:10 PM | PLATINUM | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:28:10 PM | USDJPY | UP | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:27:54 PM | COPPER | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:27:54 PM | DOGE | DOWN | 2.1 min | +0.217% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:27:54 PM | SILVER | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:27:38 PM | NEAR | DOWN | 2.4 min | +0.350% | 4¢ | ❌ Lost | -$0.15 |
| 12/22 11:27:02 PM | XRP | DOWN | 3.0 min | +0.235% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:27:02 PM | HYPE | DOWN | 3.0 min | +0.401% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:26:46 PM | BTC | DOWN | 3.2 min | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:26:31 PM | SOL | DOWN | 3.5 min | +0.297% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
