# 15-Minute 1¢ Study

*Updated Fri Dec 4, 4:02 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5324 finished bets | 1% | $206.65 | +36% | +3.88¢ | $89.75 / $116.90 |

*Expect about **79 buys a day** (~$11.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5043 | $95.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 9926 | $11.00 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5324 | -$52.10 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73169 | 73118 | 269 (0%) | 1.07% | -$5,079.20 (-57%) | Hold to the close: -$5,079.20 (-57%) |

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
| Volatility model | 43075 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 43075 | 4.5% | 0.4% (173) | -687% | ❌ Worse |
| Mean-reversion model | 43075 | 7.9% | 0.4% (173) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43075 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9926 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5324 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3082 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8258 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5043 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3288 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17678 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12328 | 97 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8182 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43287 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17439 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12392 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73118 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,079.20 | -57% | — |
| Sell at 2¢ | 3007 | 4% | -$7,741.38 | -88% | 47 sec |
| Sell at 3¢ | 2028 | 3% | -$7,732.28 | -87% | 49 sec |
| Sell at 5¢ | 1371 | 2% | -$7,604.05 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,317.35 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,757.01 | -76% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,109.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3891 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23694 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18123 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27397 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4848 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4829 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4825 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4816 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4815 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4810 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4785 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4781 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4778 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2562 | 9 | 5% | 2% | -57% | -83% | -85% |
| WTI | 2553 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2505 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2273 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2236 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2169 | 8 | 2% | 1% | -66% | -96% | -95% |
| COPPER | 2153 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2133 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2106 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2061 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1716 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1602 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1226 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 598 | 2 | 3% | 1% | -69% | -79% | -77% |
| 30YRRATE | 560 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 547 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 542 | 2 | 4% | 2% | -66% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 128 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37200 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35918 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6229 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6843 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10694 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13660 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5846 | 26 | 7% | 3% | -53% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18383 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,117 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 3:59:51 AM | USDCAD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:51 AM | PLATINUM | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:51 AM | EURUSD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:51 AM | USDJPY | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:51 AM | 30YRRATE | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:51 AM | USDMXN | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:36 AM | GOLD | DOWN | 23 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 3:59:36 AM | 5YRRATE | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:36 AM | 2YRRATE | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:18 AM | SILVER | DOWN | 42 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 3:59:18 AM | 10YRRATE | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:18 AM | GBPUSD | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:59:18 AM | NEAR | UP | 42 sec | -0.338% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:58:46 AM | AUDUSD | DOWN | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:58:46 AM | BRENT | DOWN | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:58:30 AM | NATGAS | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:58:12 AM | BNB | UP | 1.8 min | -0.264% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 3:58:12 AM | SOL | UP | 1.8 min | -0.365% | 0¢ | ❌ Lost | $0.00 |
| 12/4 3:57:56 AM | DOGE | UP | 2.0 min | -0.368% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 3:57:40 AM | HYPE | UP | 2.3 min | -0.604% | 0¢ | ❌ Lost | $0.00 |
| 12/4 3:54:35 AM | XRP | UP | 5.4 min | -0.977% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 3:54:35 AM | BTC | UP | 5.4 min | -0.882% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 3:54:35 AM | ETH | UP | 5.4 min | -0.655% | 8¢ | ❌ Lost | -$0.15 |
| 12/4 3:54:35 AM | ZEC | UP | 5.4 min | -1.570% | 3¢ | ❌ Lost | -$0.15 |
| 12/4 3:44:13 AM | BRENT | UP | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:44:13 AM | BTC | UP | 47 sec | -0.220% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:43:57 AM | PLATINUM | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:43:57 AM | COPPER | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 3:43:57 AM | WTI | UP | 63 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 3:43:42 AM | USDJPY | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
