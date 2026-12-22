# 15-Minute 1¢ Study

*Updated Tue Dec 22, 12:35 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6209 finished bets | 1% | $183.80 | +27% | +2.96¢ | $86.00 / $97.80 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5900 | $104.60 | +17% |
| Volatility model ≥ 2%, hold to the close | 11658 | -$35.70 | -3% |
| Momentum model ≥ 2%, hold to the close | 9684 | -$69.70 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87980 | 87891 | 331 (0%) | 1.07% | -$5,965.75 (-56%) | Hold to the close: -$5,965.75 (-56%) |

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
| Volatility model | 51213 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 51213 | 4.4% | 0.4% (211) | -665% | ❌ Worse |
| Mean-reversion model | 51213 | 7.9% | 0.4% (211) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51213 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11658 | 96 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6209 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3594 | 38 | +58% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9684 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5900 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3836 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21130 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14718 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9720 | 82 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51470 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20844 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15577 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87891 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 331 | 0% | -$5,965.75 | -56% | — |
| Sell at 2¢ | 3726 | 4% | -$9,252.99 | -87% | 47 sec |
| Sell at 3¢ | 2495 | 3% | -$9,248.70 | -87% | 49 sec |
| Sell at 5¢ | 1664 | 2% | -$9,112.15 | -86% | 63 sec |
| Sell at 10¢ | 996 | 1% | -$8,776.99 | -83% | 65 sec |
| Sell at 25¢ | 543 | 1% | -$8,088.42 | -76% | 80 sec |
| Sell at 50¢ | 345 | 0% | -$7,291.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4996 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28746 | 147 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 21412 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32723 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5753 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5744 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5733 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5730 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5729 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5725 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5692 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5685 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5679 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3023 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3019 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2948 | 12 | 5% | 2% | -51% | -84% | -85% |
| PLATINUM | 2689 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2640 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2607 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2544 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2537 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2515 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2452 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2148 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2027 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1654 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 758 | 2 | 2% | 1% | -75% | -96% | -94% |
| 10YRRATE | 746 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 722 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 421 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 305 | 1 | 3% | 1% | -69% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44475 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43416 | 150 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6928 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7788 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12447 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16711 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7536 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21045 | 101 | 4% | 2% | -43% | -85% | -85% |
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
| 12/22 12:29:50 PM | COPPER | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:29:50 PM | PLATINUM | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:29:31 PM | HYPE | DOWN | 28 sec | +0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:29:31 PM | USDJPY | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:29:15 PM | USDCAD | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:43 PM | NATGAS | UP | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:43 PM | ETH | DOWN | 77 sec | +0.241% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:28:43 PM | 2YRRATE | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:43 PM | BTC | DOWN | 77 sec | +0.167% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:28:22 PM | NEAR | DOWN | 1.6 min | +0.233% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:22 PM | SILVER | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:06 PM | DOGE | DOWN | 1.9 min | +0.225% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:06 PM | BNB | DOWN | 1.9 min | +0.018% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:06 PM | 5YRRATE | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:06 PM | SOL | DOWN | 1.9 min | +0.237% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:28:06 PM | INX | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:27:35 PM | XRP | UP | 2.4 min | -0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:27:14 PM | BRENT | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:27:14 PM | WTI | DOWN | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:27:14 PM | ZEC | DOWN | 2.8 min | +0.395% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:27:14 PM | 10YRRATE | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:26:58 PM | 30YRRATE | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:46 PM | PLATINUM | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:46 PM | AUDUSD | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:30 PM | BNB | UP | 30 sec | -0.106% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:30 PM | HYPE | DOWN | 30 sec | +0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:14:30 PM | SOL | UP | 30 sec | -0.050% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:14:30 PM | XRP | DOWN | 30 sec | +0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:14:30 PM | EURUSD | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:13:39 PM | 2YRRATE | UP | 80 sec | — | 3¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
