# 15-Minute 1¢ Study

*Updated Mon Dec 21, 6:34 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6148 finished bets | 1% | $189.95 | +29% | +3.09¢ | $89.15 / $100.80 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5848 | $109.70 | +18% |
| Volatility model ≥ 2%, hold to the close | 11543 | -$36.65 | -3% |
| Momentum model ≥ 2%, hold to the close | 9592 | -$60.25 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86611 | 86530 | 325 (0%) | 1.07% | -$5,881.90 (-56%) | Hold to the close: -$5,881.90 (-56%) |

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
| Volatility model | 50658 | 4.5% | 0.4% (208) | -644% | ❌ Worse |
| Momentum model | 50658 | 4.4% | 0.4% (208) | -668% | ❌ Worse |
| Mean-reversion model | 50658 | 7.9% | 0.4% (208) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50658 | 208 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11543 | 95 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6148 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3567 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9592 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5848 | 52 | +18% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3806 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20895 | 135 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14561 | 111 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9622 | 81 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50915 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20452 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15163 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86530 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 325 | 0% | -$5,881.90 | -56% | — |
| Sell at 2¢ | 3664 | 4% | -$9,101.26 | -87% | 47 sec |
| Sell at 3¢ | 2449 | 3% | -$9,098.79 | -87% | 49 sec |
| Sell at 5¢ | 1639 | 2% | -$8,960.55 | -86% | 63 sec |
| Sell at 10¢ | 982 | 1% | -$8,641.48 | -83% | 65 sec |
| Sell at 25¢ | 534 | 1% | -$7,978.36 | -76% | 80 sec |
| Sell at 50¢ | 339 | 0% | -$7,191.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4918 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28291 | 146 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21079 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32228 | 84 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5689 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5685 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5671 | 25 | 7% | 3% | -44% | -82% | -82% |
| DOGE | 5668 | 18 | 5% | 2% | -59% | -86% | -86% |
| SOL | 5667 | 22 | 5% | 2% | -49% | -86% | -87% |
| BNB | 5662 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5633 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5623 | 29 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 5617 | 22 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2971 | 11 | 4% | 1% | -54% | -78% | -79% |
| GOLD | 2961 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2896 | 11 | 5% | 2% | -54% | -84% | -85% |
| PLATINUM | 2640 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2591 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2558 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2501 | 7 | 2% | 1% | -74% | -82% | -81% |
| USDJPY | 2490 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2475 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2405 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2097 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1978 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1603 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 723 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 720 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 697 | 3 | 3% | 2% | -60% | -95% | -96% |
| 2YRRATE | 646 | 4 | 3% | 1% | -42% | -66% | -65% |
| USDMXN | 388 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43793 | 177 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42737 | 148 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6882 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7706 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12295 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16497 | 78 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7475 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19961 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,387 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 6:29:44 AM | AUDUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:29:29 AM | SOL | UP | 30 sec | -0.122% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:28:39 AM | ZEC | UP | 81 sec | -0.150% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:28:24 AM | GOLD | UP | 1.6 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/21 6:28:24 AM | DOGE | UP | 1.6 min | -0.175% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:28:04 AM | XRP | UP | 1.9 min | -0.146% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:27:48 AM | BTC | UP | 2.2 min | -0.201% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:27:32 AM | BNB | UP | 2.5 min | -0.171% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:27:32 AM | NEAR | UP | 2.5 min | -0.316% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:26:44 AM | BRENT | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:26:09 AM | HYPE | UP | 3.9 min | -0.510% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:26:09 AM | PLATINUM | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:26:09 AM | ETH | UP | 3.9 min | -0.334% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:26:09 AM | USDJPY | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:25:35 AM | WTI | DOWN | 4.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:14:55 AM | PLATINUM | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:14:55 AM | AUDUSD | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:14:39 AM | ETH | DOWN | 21 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:14:24 AM | GBPUSD | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:14:24 AM | COPPER | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:14:24 AM | USDJPY | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:14:24 AM | NEAR | DOWN | 35 sec | +0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:14:08 AM | XRP | DOWN | 51 sec | +0.106% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:14:08 AM | BNB | DOWN | 51 sec | +0.084% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:13:52 AM | HYPE | DOWN | 67 sec | +0.166% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:13:52 AM | EURUSD | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:13:52 AM | ZEC | DOWN | 67 sec | +0.191% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:13:07 AM | BRENT | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:13:07 AM | WTI | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:12:35 AM | NATGAS | DOWN | 2.4 min | — | 3¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
