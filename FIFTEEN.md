# 15-Minute 1¢ Study

*Updated Wed Dec 30, 12:19 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6818 finished bets | 1% | $145.35 | +20% | +2.13¢ | $109.45 / $35.90 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6434 | $63.85 | +9% |
| Momentum model ≥ 2%, hold to the close | 10576 | -$115.25 | -10% |
| Volatility model ≥ 2%, hold to the close | 12841 | -$121.15 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97094 | 97005 | 367 (0%) | 1.07% | -$6,539.20 (-56%) | Hold to the close: -$6,539.20 (-56%) |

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
| Volatility model | 56577 | 4.5% | 0.4% (230) | -637% | ❌ Worse |
| Momentum model | 56577 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56577 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56577 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12841 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6818 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3949 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10576 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6434 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4179 | 35 | +22% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23369 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16326 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10771 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56836 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22919 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17250 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97005 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,539.20 | -56% | — |
| Sell at 2¢ | 4204 | 4% | -$10,136.16 | -87% | 47 sec |
| Sell at 3¢ | 2822 | 3% | -$10,114.62 | -87% | 49 sec |
| Sell at 5¢ | 1870 | 2% | -$9,943.70 | -85% | 63 sec |
| Sell at 10¢ | 1104 | 1% | -$9,544.96 | -82% | 66 sec |
| Sell at 25¢ | 599 | 1% | -$8,798.51 | -75% | 81 sec |
| Sell at 50¢ | 380 | 0% | -$7,922.20 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5746 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 31916 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23380 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35947 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6346 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6340 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6336 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6326 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6323 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6319 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6287 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6283 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6276 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3332 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3268 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3206 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2936 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2869 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2841 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2786 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2765 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2765 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2677 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2400 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2259 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1949 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 838 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 803 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 800 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 717 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 597 | 2 | 2% | 1% | -69% | -81% | -81% |
| INX | 361 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49073 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47932 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7582 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8577 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13803 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18626 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8186 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23415 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,596 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 12:14:42 PM | AUDUSD | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:14:42 PM | BTC | DOWN | 17 sec | +0.037% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:14:42 PM | ETH | DOWN | 17 sec | +0.056% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:14:26 PM | 2YRRATE | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:14:26 PM | DOGE | DOWN | 33 sec | +0.083% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:14:26 PM | SOL | DOWN | 33 sec | +0.111% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:14:10 PM | BNB | DOWN | 49 sec | +0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:14:10 PM | HYPE | DOWN | 49 sec | +0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:13:54 PM | 30YRRATE | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:13:54 PM | USDCAD | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:13:54 PM | XRP | DOWN | 66 sec | +0.135% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:13:54 PM | ZEC | DOWN | 66 sec | +0.358% | 0¢ | ❌ Lost | $0.00 |
| 12/30 12:13:35 PM | 5YRRATE | UP | 85 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:13:19 PM | 10YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:13:19 PM | GBPUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:13:03 PM | EURUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:12:47 PM | USDJPY | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:11:20 PM | GOLD | DOWN | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:11:04 PM | BRENT | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:11:04 PM | NEAR | DOWN | 3.9 min | +0.832% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:11:04 PM | WTI | UP | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:10:32 PM | COPPER | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:10:32 PM | PLATINUM | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 12:09:58 PM | NATGAS | UP | 5.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:09:26 PM | SILVER | DOWN | 5.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:07:09 PM | PALLADIUM | DOWN | 7.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:59:48 AM | 30YRRATE | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:59:48 AM | BRENT | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:59:48 AM | COPPER | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:59:48 AM | NATGAS | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
