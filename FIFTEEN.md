# 15-Minute 1¢ Study

*Updated Wed Dec 30, 3:05 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6801 finished bets | 1% | $147.00 | +20% | +2.16¢ | $110.35 / $36.65 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6418 | $65.65 | +10% |
| Momentum model ≥ 2%, hold to the close | 10542 | -$111.20 | -9% |
| Volatility model ≥ 2%, hold to the close | 12805 | -$116.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96540 | 96451 | 364 (0%) | 1.07% | -$6,514.45 (-56%) | Hold to the close: -$6,514.45 (-56%) |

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
| Volatility model | 56340 | 4.5% | 0.4% (229) | -640% | ❌ Worse |
| Momentum model | 56340 | 4.4% | 0.4% (229) | -663% | ❌ Worse |
| Mean-reversion model | 56340 | 7.9% | 0.4% (229) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56340 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12805 | 100 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6801 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3943 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10542 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6418 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4173 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23283 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16267 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10733 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56599 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22757 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17095 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96451 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,514.45 | -56% | — |
| Sell at 2¢ | 4178 | 4% | -$10,076.17 | -87% | 47 sec |
| Sell at 3¢ | 2803 | 3% | -$10,055.28 | -87% | 49 sec |
| Sell at 5¢ | 1858 | 2% | -$9,898.75 | -85% | 63 sec |
| Sell at 10¢ | 1097 | 1% | -$9,501.38 | -82% | 66 sec |
| Sell at 25¢ | 593 | 1% | -$8,765.62 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,903.20 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5701 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31707 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23260 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35767 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6319 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6315 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6309 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6299 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6297 | 25 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 6293 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6261 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6256 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6250 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3311 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3245 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3184 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2915 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2849 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2823 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2767 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2747 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2747 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2658 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2380 | 12 | 3% | 1% | -53% | -91% | -91% |
| USDCAD | 2242 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1930 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 828 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 797 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 790 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 710 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 581 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48761 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47690 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7566 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8543 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13761 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18521 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8146 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24207 | 70 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,608 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 2:59:46 AM | 5YRRATE | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:59:46 AM | AUDUSD | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:59:46 AM | BTC | UP | 14 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/30 2:59:46 AM | XRP | UP | 14 sec | -0.026% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:59:22 AM | DOGE | DOWN | 38 sec | +0.045% | 0¢ | ❌ Lost | $0.00 |
| 12/30 2:59:22 AM | GOLD | UP | 38 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:59:22 AM | NEAR | UP | 38 sec | -0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:59:06 AM | COPPER | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:59:06 AM | USDJPY | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:58:50 AM | ETH | UP | 70 sec | -0.091% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:58:50 AM | EURUSD | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:58:33 AM | PLATINUM | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:58:33 AM | SILVER | UP | 86 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:58:33 AM | USDMXN | DOWN | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:57:52 AM | GBPUSD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:57:21 AM | HYPE | DOWN | 2.6 min | +0.267% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:57:21 AM | SOL | UP | 2.6 min | -0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:57:21 AM | ZEC | UP | 2.6 min | -0.385% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:55:36 AM | WTI | UP | 4.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:55:20 AM | BRENT | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:54:51 AM | USDCAD | DOWN | 5.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:44 AM | 2YRRATE | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:44 AM | AUDUSD | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:44 AM | BNB | DOWN | 15 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/30 2:44:44 AM | ETH | DOWN | 15 sec | +0.063% | 0¢ | ❌ Lost | $0.00 |
| 12/30 2:44:44 AM | EURUSD | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:44 AM | GOLD | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:44 AM | PLATINUM | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:44 AM | USDCAD | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 2:44:18 AM | 5YRRATE | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
