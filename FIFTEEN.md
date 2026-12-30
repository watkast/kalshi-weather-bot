# 15-Minute 1¢ Study

*Updated Wed Dec 30, 12:48 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6791 finished bets | 1% | $148.05 | +20% | +2.18¢ | $110.95 / $37.10 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6409 | $66.55 | +10% |
| Momentum model ≥ 2%, hold to the close | 10530 | -$109.85 | -9% |
| Volatility model ≥ 2%, hold to the close | 12785 | -$114.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96343 | 96254 | 364 (0%) | 1.07% | -$6,489.70 (-56%) | Hold to the close: -$6,489.70 (-56%) |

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
| Volatility model | 56262 | 4.5% | 0.4% (229) | -638% | ❌ Worse |
| Momentum model | 56262 | 4.4% | 0.4% (229) | -662% | ❌ Worse |
| Mean-reversion model | 56262 | 7.9% | 0.4% (229) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56262 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12785 | 100 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6791 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3936 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10530 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6409 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4167 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23247 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16236 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10716 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56521 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22698 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17035 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96254 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,489.70 | -56% | — |
| Sell at 2¢ | 4171 | 4% | -$10,053.24 | -87% | 47 sec |
| Sell at 3¢ | 2798 | 3% | -$10,032.48 | -87% | 49 sec |
| Sell at 5¢ | 1856 | 2% | -$9,875.30 | -85% | 63 sec |
| Sell at 10¢ | 1096 | 1% | -$9,477.94 | -82% | 66 sec |
| Sell at 25¢ | 592 | 1% | -$8,744.18 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,878.45 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5688 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31641 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23224 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35685 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6311 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6306 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6300 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6291 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6288 | 25 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 6284 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6253 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6247 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6241 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3303 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3236 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3177 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2907 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2842 | 12 | 3% | 1% | -61% | -88% | -88% |
| GBPUSD | 2819 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2759 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2741 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2740 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2653 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2373 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2233 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1922 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 823 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 705 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 575 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48655 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47599 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7557 | 27 | 1% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8530 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13743 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18493 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8136 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24010 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,613 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 12:44:57 AM | NATGAS | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:44:57 AM | PLATINUM | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:44:00 AM | BRENT | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:44:00 AM | GBPUSD | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:44:00 AM | WTI | DOWN | 59 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:43:44 AM | COPPER | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:43:44 AM | SILVER | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:43:03 AM | GOLD | UP | 1.9 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:42:30 AM | HYPE | DOWN | 2.5 min | +0.269% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:41:36 AM | USDCAD | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:41:19 AM | AUDUSD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:40:39 AM | BTC | DOWN | 4.3 min | +0.276% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 12:40:39 AM | DOGE | DOWN | 4.3 min | +0.388% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:40:39 AM | ZEC | DOWN | 4.3 min | +1.601% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:40:08 AM | ETH | DOWN | 4.8 min | +0.367% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:39:09 AM | BNB | DOWN | 5.8 min | +0.221% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:38:52 AM | SOL | DOWN | 6.1 min | +0.362% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 12:38:52 AM | XRP | DOWN | 6.1 min | +0.345% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:37:55 AM | NEAR | DOWN | 7.1 min | +1.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:29:51 AM | GBPUSD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:29:51 AM | USDCAD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:29:51 AM | ZEC | UP | 9 sec | -0.023% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:29:35 AM | AUDUSD | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:29:19 AM | COPPER | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:29:19 AM | NEAR | DOWN | 41 sec | +0.156% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:29:04 AM | EURUSD | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:29:04 AM | USDJPY | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:28:39 AM | BRENT | DOWN | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:28:39 AM | DOGE | UP | 81 sec | -0.230% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:28:39 AM | SILVER | UP | 81 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
