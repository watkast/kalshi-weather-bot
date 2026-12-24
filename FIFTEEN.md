# 15-Minute 1¢ Study

*Updated Thu Dec 24, 11:32 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6326 finished bets | 1% | $185.05 | +27% | +2.93¢ | $80.45 / $104.60 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6013 | $107.20 | +17% |
| Volatility model ≥ 2%, hold to the close | 11901 | -$36.80 | -3% |
| Momentum model ≥ 2%, hold to the close | 9878 | -$77.75 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90534 | 90445 | 340 (0%) | 1.07% | -$6,150.55 (-56%) | Hold to the close: -$6,150.55 (-56%) |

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
| Volatility model | 52411 | 4.5% | 0.4% (217) | -635% | ❌ Worse |
| Momentum model | 52411 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52411 | 7.9% | 0.4% (217) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52411 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11901 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6326 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3662 | 39 | +59% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9878 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6013 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3907 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21617 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15064 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9948 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52668 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21574 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16203 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90445 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,150.55 | -56% | — |
| Sell at 2¢ | 3853 | 4% | -$9,502.77 | -87% | 47 sec |
| Sell at 3¢ | 2576 | 3% | -$9,499.91 | -87% | 49 sec |
| Sell at 5¢ | 1713 | 2% | -$9,363.10 | -86% | 63 sec |
| Sell at 10¢ | 1019 | 1% | -$9,015.66 | -83% | 65 sec |
| Sell at 25¢ | 554 | 1% | -$8,320.81 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,512.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5177 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29567 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22005 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33681 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5886 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5879 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5869 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5864 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5859 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5858 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5824 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5819 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5810 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3120 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3115 | 11 | 4% | 2% | -56% | -79% | -80% |
| SILVER | 3048 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2725 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2692 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2633 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2620 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2601 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2534 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2244 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2105 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1745 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 793 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 483 | 1 | 1% | 0% | -81% | -80% | -80% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45727 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44718 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7038 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7923 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12726 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17116 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7805 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21214 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,324 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 11:29:46 AM | GBPUSD | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:28:39 AM | PALLADIUM | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:28:39 AM | USDJPY | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:28:07 AM | NATGAS | DOWN | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:28:07 AM | PLATINUM | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:28:07 AM | SILVER | DOWN | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:26:24 AM | GOLD | DOWN | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:26:08 AM | AUDUSD | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:26:08 AM | NEAR | UP | 3.9 min | -0.902% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:26:08 AM | ZEC | UP | 3.9 min | -1.218% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:24:43 AM | BRENT | DOWN | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:24:43 AM | WTI | DOWN | 5.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:24:07 AM | BNB | UP | 5.9 min | -0.580% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:23:51 AM | BTC | UP | 6.1 min | -0.868% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:23:51 AM | SOL | UP | 6.1 min | -0.824% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:23:35 AM | DOGE | UP | 6.4 min | -0.809% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:23:35 AM | XRP | UP | 6.4 min | -1.055% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:23:12 AM | HYPE | UP | 6.8 min | -0.904% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:22:56 AM | ETH | UP | 7.1 min | -0.782% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:55 AM | USDCAD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:55 AM | USDMXN | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:39 AM | AUDUSD | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:23 AM | COPPER | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:07 AM | 30YRRATE | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:07 AM | DOGE | UP | 53 sec | -0.216% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:07 AM | NATGAS | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:44 AM | 10YRRATE | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:44 AM | XRP | UP | 75 sec | -0.294% | 2¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:28 AM | 2YRRATE | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:28 AM | EURUSD | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
