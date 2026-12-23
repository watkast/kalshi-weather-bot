# 15-Minute 1¢ Study

*Updated Tue Dec 22, 10:47 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6244 finished bets | 1% | $179.30 | +27% | +2.87¢ | $83.75 / $95.55 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5925 | $101.90 | +16% |
| Volatility model ≥ 2%, hold to the close | 11731 | -$45.15 | -3% |
| Momentum model ≥ 2%, hold to the close | 9736 | -$76.15 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88668 | 88579 | 337 (0%) | 1.07% | -$5,968.45 (-56%) | Hold to the close: -$5,968.45 (-56%) |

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
| Volatility model | 51561 | 4.5% | 0.4% (215) | -632% | ❌ Worse |
| Momentum model | 51561 | 4.4% | 0.4% (215) | -657% | ❌ Worse |
| Mean-reversion model | 51561 | 7.9% | 0.4% (215) | -772% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51561 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11731 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6244 | 61 | +27% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3607 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9736 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5925 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3851 | 34 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21299 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14842 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9799 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51818 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21041 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15720 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88579 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 337 | 0% | -$5,968.45 | -56% | — |
| Sell at 2¢ | 3774 | 4% | -$9,313.21 | -87% | 47 sec |
| Sell at 3¢ | 2525 | 3% | -$9,309.70 | -87% | 49 sec |
| Sell at 5¢ | 1684 | 2% | -$9,171.85 | -86% | 63 sec |
| Sell at 10¢ | 1010 | 1% | -$8,817.35 | -83% | 66 sec |
| Sell at 25¢ | 550 | 1% | -$8,123.95 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,322.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5037 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29024 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21555 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32949 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5792 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5782 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5774 | 26 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5769 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5767 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5764 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5728 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5724 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5718 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3048 | 10 | 6% | 2% | -59% | -83% | -84% |
| WTI | 3045 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 2977 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2714 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2663 | 11 | 3% | 2% | -61% | -91% | -91% |
| GBPUSD | 2628 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2567 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2558 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2538 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2476 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2175 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2049 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1676 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 434 | 1 | 1% | 0% | -78% | -77% | -77% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44839 | 183 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43740 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6943 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7806 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12492 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16827 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7690 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24272 | 69 | 4% | 2% | -67% | -89% | -89% |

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
| 12/22 10:44:48 PM | DOGE | DOWN | 12 sec | +0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:44:16 PM | EURUSD | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:44:01 PM | SOL | DOWN | 58 sec | +0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:44:01 PM | BTC | DOWN | 58 sec | +0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:43:41 PM | NATGAS | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:43:09 PM | NEAR | DOWN | 1.8 min | +0.323% | 2¢ | ❌ Lost | -$0.15 |
| 12/22 10:42:17 PM | SILVER | DOWN | 2.7 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/22 10:42:17 PM | BNB | DOWN | 2.7 min | +0.170% | 3¢ | ❌ Lost | -$0.15 |
| 12/22 10:42:17 PM | ETH | DOWN | 2.7 min | +0.248% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:42:17 PM | XRP | DOWN | 2.7 min | +0.236% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:42:01 PM | AUDUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:41:27 PM | HYPE | DOWN | 3.5 min | +0.688% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:38:55 PM | ZEC | DOWN | 6.1 min | +1.312% | 3¢ | ❌ Lost | -$0.15 |
| 12/22 10:38:02 PM | GOLD | DOWN | 7.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:29:19 PM | COPPER | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:28:41 PM | USDJPY | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:28:25 PM | PLATINUM | UP | 1.6 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 10:28:09 PM | USDMXN | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:27:15 PM | GOLD | UP | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:27:15 PM | XRP | UP | 2.7 min | -0.328% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:59 PM | HYPE | UP | 3.0 min | -0.477% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:59 PM | SILVER | UP | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:59 PM | SOL | UP | 3.0 min | -0.393% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:26:43 PM | NATGAS | UP | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:43 PM | BNB | UP | 3.3 min | -0.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:43 PM | ETH | UP | 3.3 min | -0.354% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:43 PM | NEAR | UP | 3.3 min | -0.740% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:26:43 PM | BTC | UP | 3.3 min | -0.297% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:26:43 PM | DOGE | UP | 3.3 min | -0.395% | 3¢ | ❌ Lost | -$0.15 |
| 12/22 10:25:36 PM | ZEC | UP | 4.4 min | -1.427% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
