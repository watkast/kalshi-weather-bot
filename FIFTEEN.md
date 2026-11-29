# 15-Minute 1¢ Study

*Updated Sat Nov 28, 5:51 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5124 finished bets | 1% | $200.70 | +36% | +3.92¢ | $101.60 / $99.10 |

*Expect about **83 buys a day** (~$12.45/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4850 | $102.25 | +20% |
| Volatility model ≥ 2%, hold to the close | 9540 | $15.35 | +1% |
| Momentum model ≥ 2%, hold to the close | 7933 | -$42.55 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70206 | 70170 | 261 (0%) | 1.07% | -$4,827.75 (-57%) | Hold to the close: -$4,827.75 (-57%) |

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
| Volatility model | 41606 | 4.6% | 0.4% (169) | -662% | ❌ Worse |
| Momentum model | 41606 | 4.5% | 0.4% (169) | -684% | ❌ Worse |
| Mean-reversion model | 41606 | 7.9% | 0.4% (169) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 41606 | 169 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9540 | 82 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5124 | 54 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 2984 | 33 | +65% | -61% | -59% | -56% |
| Momentum model ≥ 2% | 7933 | 61 | -5% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4850 | 44 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3173 | 29 | +33% | -64% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17005 | 114 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 11847 | 94 | -11% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 7866 | 67 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 41818 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 16665 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11687 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70170 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 261 | 0% | -$4,827.75 | -57% | — |
| Sell at 2¢ | 2875 | 4% | -$7,412.25 | -87% | 47 sec |
| Sell at 3¢ | 1930 | 3% | -$7,407.05 | -87% | 48 sec |
| Sell at 5¢ | 1306 | 2% | -$7,282.85 | -86% | 62 sec |
| Sell at 10¢ | 803 | 1% | -$6,995.82 | -82% | 65 sec |
| Sell at 25¢ | 432 | 1% | -$6,463.83 | -76% | 80 sec |
| Sell at 50¢ | 274 | 0% | -$5,862.25 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3644 | 17 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 22747 | 117 | 7% | 3% | -49% | -86% | -86% |
| 1–2 min | 17433 | 60 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 26333 | 67 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4682 | 22 | 5% | 2% | -37% | -88% | -87% |
| HYPE | 4667 | 16 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4661 | 20 | 4% | 2% | -44% | -87% | -86% |
| BNB | 4655 | 22 | 5% | 2% | -39% | -86% | -85% |
| DOGE | 4652 | 13 | 4% | 2% | -64% | -86% | -86% |
| ETH | 4648 | 19 | 6% | 3% | -48% | -82% | -82% |
| BTC | 4623 | 25 | 5% | 2% | -25% | -86% | -88% |
| NEAR | 4616 | 18 | 5% | 2% | -49% | -85% | -86% |
| XRP | 4614 | 16 | 4% | 2% | -56% | -89% | -88% |
| GOLD | 2456 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2451 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2406 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2173 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2134 | 7 | 3% | 1% | -69% | -91% | -90% |
| GBPUSD | 2078 | 8 | 2% | 1% | -64% | -96% | -95% |
| COPPER | 2061 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2028 | 6 | 2% | 1% | -72% | -97% | -96% |
| NATGAS | 2023 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1963 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1604 | 7 | 2% | 1% | -59% | -90% | -90% |
| USDCAD | 1504 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1132 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 70 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 35716 | 135 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34454 | 126 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6075 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6667 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10375 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13162 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5524 | 24 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16784 | 51 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16652 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17245 | 76 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 19489 | 52 | 4% | 2% | -69% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,143 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/28 5:44:52 PM | BTC | UP | 8 sec | -0.018% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:44:52 PM | BNB | DOWN | 8 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 11/28 5:44:36 PM | XRP | DOWN | 24 sec | +0.032% | 0¢ | ❌ Lost | $0.00 |
| 11/28 5:44:20 PM | NEAR | DOWN | 40 sec | -0.034% | 0¢ | ❌ Lost | $0.00 |
| 11/28 5:44:20 PM | HYPE | UP | 40 sec | -0.127% | 0¢ | ❌ Lost | $0.00 |
| 11/28 5:44:20 PM | SOL | DOWN | 40 sec | +0.002% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:42:57 PM | ETH | DOWN | 2.0 min | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:41:03 PM | ZEC | DOWN | 4.0 min | +0.371% | 2¢ | ❌ Lost | -$0.15 |
| 11/28 5:28:27 PM | ZEC | UP | 1.6 min | -0.235% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:28:27 PM | HYPE | UP | 1.6 min | -0.356% | 0¢ | ❌ Lost | -$0.15 |
| 11/28 5:27:55 PM | NEAR | UP | 2.1 min | -0.331% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:27:04 PM | BTC | UP | 2.9 min | -0.165% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:27:04 PM | SOL | UP | 2.9 min | -0.217% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:26:32 PM | XRP | UP | 3.5 min | -0.192% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:24:18 PM | DOGE | UP | 5.7 min | -0.331% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:24:18 PM | BNB | UP | 5.7 min | -0.258% | 2¢ | ❌ Lost | -$0.15 |
| 11/28 5:23:27 PM | ETH | UP | 6.5 min | -0.322% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:14:28 PM | XRP | UP | 31 sec | -0.149% | 0¢ | ❌ Lost | $0.00 |
| 11/28 5:13:20 PM | NEAR | UP | 1.6 min | -0.303% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:13:04 PM | ETH | UP | 1.9 min | -0.072% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:12:48 PM | BTC | UP | 2.2 min | -0.098% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:12:48 PM | BNB | UP | 2.2 min | -0.105% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:11:55 PM | ZEC | UP | 3.1 min | -0.304% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:11:55 PM | SOL | UP | 3.1 min | -0.184% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 5:11:40 PM | DOGE | UP | 3.3 min | -0.192% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 4:59:28 PM | DOGE | DOWN | 32 sec | -0.012% | 0¢ | ❌ Lost | $0.00 |
| 11/28 4:59:28 PM | HYPE | UP | 32 sec | -0.137% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 4:59:12 PM | XRP | DOWN | 48 sec | +0.032% | 1¢ | ❌ Lost | -$0.15 |
| 11/28 4:58:56 PM | NEAR | DOWN | 64 sec | +0.122% | 0¢ | ❌ Lost | $0.00 |
| 11/28 4:58:03 PM | ETH | UP | 1.9 min | -0.065% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
