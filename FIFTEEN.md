# 15-Minute 1¢ Study

*Updated Tue Dec 22, 10:18 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6200 finished bets | 1% | $184.70 | +28% | +2.98¢ | $86.30 / $98.40 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5891 | $105.35 | +17% |
| Volatility model ≥ 2%, hold to the close | 11643 | -$33.90 | -2% |
| Momentum model ≥ 2%, hold to the close | 9672 | -$68.65 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87786 | 87697 | 329 (0%) | 1.07% | -$5,969.90 (-56%) | Hold to the close: -$5,969.90 (-56%) |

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
| Volatility model | 51134 | 4.5% | 0.4% (211) | -639% | ❌ Worse |
| Momentum model | 51134 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 51134 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51134 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11643 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6200 | 61 | +28% | -73% | -71% | -68% |
| Volatility model ≥ 10% | 3588 | 38 | +58% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9672 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5891 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3830 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21096 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14696 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9703 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51391 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20789 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15517 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87697 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,969.90 | -56% | — |
| Sell at 2¢ | 3713 | 4% | -$9,232.52 | -87% | 47 sec |
| Sell at 3¢ | 2486 | 3% | -$9,228.36 | -87% | 49 sec |
| Sell at 5¢ | 1661 | 2% | -$9,090.25 | -86% | 63 sec |
| Sell at 10¢ | 994 | 1% | -$8,755.76 | -83% | 66 sec |
| Sell at 25¢ | 542 | 1% | -$8,081.88 | -76% | 80 sec |
| Sell at 50¢ | 344 | 0% | -$7,287.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4992 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28683 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21361 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32647 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5744 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5735 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5724 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5722 | 23 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5720 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5716 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5684 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5676 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5670 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3017 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3011 | 10 | 6% | 2% | -59% | -82% | -84% |
| SILVER | 2939 | 11 | 5% | 2% | -55% | -84% | -85% |
| PLATINUM | 2681 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2636 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2603 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2539 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2531 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2511 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2445 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2141 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2021 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1646 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 751 | 1 | 2% | 1% | -88% | -96% | -94% |
| 10YRRATE | 739 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 718 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 661 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 419 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 297 | 1 | 3% | 1% | -69% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44397 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43300 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6915 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7780 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12430 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16680 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7526 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20523 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21001 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,350 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 10:14:57 AM | NATGAS | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:14:42 AM | NEAR | UP | 17 sec | -0.406% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:14:42 AM | 30YRRATE | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:14:23 AM | BRENT | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:14:07 AM | USDJPY | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:14:07 AM | 2YRRATE | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:14:07 AM | 5YRRATE | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:51 AM | WTI | UP | 68 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:13:51 AM | GOLD | UP | 68 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:51 AM | COPPER | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:35 AM | PLATINUM | UP | 85 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:16 AM | 10YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:16 AM | DOGE | UP | 1.7 min | -0.294% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:00 AM | HYPE | UP | 2.0 min | -0.276% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:13:00 AM | USDCAD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:12:28 AM | PALLADIUM | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:12:05 AM | SILVER | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:12:05 AM | ETH | UP | 2.9 min | -0.248% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:11:33 AM | BNB | UP | 3.5 min | -0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:11:18 AM | AUDUSD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:11:18 AM | XRP | UP | 3.7 min | -0.311% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:11:01 AM | INX | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:10:13 AM | BTC | UP | 4.8 min | -0.391% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:10:13 AM | SOL | UP | 4.8 min | -0.367% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:09:58 AM | GBPUSD | UP | 5.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:09:42 AM | EURUSD | UP | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:59:56 AM | PALLADIUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:59:56 AM | GOLD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:59:56 AM | COPPER | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:59:56 AM | 30YRRATE | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
