# 15-Minute 1¢ Study

*Updated Tue Dec 22, 1:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6211 finished bets | 1% | $183.50 | +27% | +2.95¢ | $85.85 / $97.65 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5903 | $104.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 11660 | -$36.00 | -3% |
| Momentum model ≥ 2%, hold to the close | 9687 | -$70.00 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88043 | 87954 | 331 (0%) | 1.07% | -$5,973.85 (-56%) | Hold to the close: -$5,973.85 (-56%) |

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
| Volatility model | 51239 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 51239 | 4.4% | 0.4% (211) | -665% | ❌ Worse |
| Mean-reversion model | 51239 | 7.9% | 0.4% (211) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51239 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11660 | 96 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6211 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3596 | 38 | +58% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9687 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5903 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3838 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21140 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14723 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9725 | 82 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51496 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20862 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15596 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87954 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 331 | 0% | -$5,973.85 | -56% | — |
| Sell at 2¢ | 3730 | 4% | -$9,260.05 | -87% | 47 sec |
| Sell at 3¢ | 2498 | 3% | -$9,255.63 | -87% | 49 sec |
| Sell at 5¢ | 1665 | 2% | -$9,119.60 | -86% | 63 sec |
| Sell at 10¢ | 997 | 1% | -$8,783.78 | -83% | 65 sec |
| Sell at 25¢ | 543 | 1% | -$8,096.52 | -76% | 80 sec |
| Sell at 50¢ | 345 | 0% | -$7,299.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5006 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28767 | 147 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 21424 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32743 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5756 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5747 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5736 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5733 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5732 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5728 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5694 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5688 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5682 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3025 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3022 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2951 | 12 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2692 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2642 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2608 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2547 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2539 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2516 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2454 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2150 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2030 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1655 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 760 | 2 | 2% | 1% | -75% | -96% | -94% |
| 10YRRATE | 748 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 724 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 421 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 308 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44497 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43457 | 150 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6932 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7789 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12449 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16720 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7546 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21108 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,346 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 1:14:43 PM | BTC | DOWN | 16 sec | +0.023% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:14:27 PM | COPPER | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:14:11 PM | ETH | UP | 48 sec | -0.132% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:14:11 PM | INX | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:14:11 PM | AUDUSD | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:34 PM | GOLD | UP | 86 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 1:13:18 PM | USDCAD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:12:27 PM | PLATINUM | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 1:12:11 PM | XRP | DOWN | 2.8 min | +0.295% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:12:11 PM | DOGE | DOWN | 2.8 min | +0.441% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:12:11 PM | SOL | DOWN | 2.8 min | +0.387% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:11:40 PM | BNB | DOWN | 3.3 min | +0.142% | 2¢ | ❌ Lost | -$0.15 |
| 12/22 1:11:04 PM | SILVER | UP | 3.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 1:10:33 PM | NEAR | DOWN | 4.4 min | +2.338% | 0¢ | ❌ Lost | $0.00 |
| 12/22 1:10:11 PM | HYPE | DOWN | 4.8 min | +0.917% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 1:09:25 PM | ZEC | DOWN | 5.6 min | +5.506% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:59:45 PM | COPPER | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:59:45 PM | WTI | DOWN | 14 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:29 PM | GOLD | UP | 30 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:59:13 PM | USDJPY | UP | 46 sec | — | 3¢ | ❌ Lost | -$0.15 |
| 12/22 12:59:13 PM | INX | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:57 PM | PALLADIUM | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:57 PM | SILVER | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:38 PM | 30YRRATE | UP | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:38 PM | PLATINUM | UP | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:22 PM | 5YRRATE | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:22 PM | EURUSD | DOWN | 1.6 min | — | 13¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:22 PM | GBPUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:58:06 PM | USDCAD | UP | 1.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 12:57:50 PM | 10YRRATE | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
