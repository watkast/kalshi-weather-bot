# 15-Minute 1¢ Study

*Updated Wed Dec 30, 7:22 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6842 finished bets | 1% | $142.80 | +19% | +2.09¢ | $108.10 / $34.70 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6459 | $61.30 | +9% |
| Momentum model ≥ 2%, hold to the close | 10613 | -$119.15 | -10% |
| Volatility model ≥ 2%, hold to the close | 12897 | -$128.05 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97379 | 97288 | 368 (0%) | 1.07% | -$6,559.25 (-56%) | Hold to the close: -$6,559.25 (-56%) |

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
| Volatility model | 56736 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56736 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56736 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56736 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12897 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6842 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3957 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10613 | 77 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6459 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4193 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23460 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16395 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10816 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56995 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22993 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17300 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97288 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 368 | 0% | -$6,559.25 | -56% | — |
| Sell at 2¢ | 4222 | 4% | -$10,165.53 | -87% | 47 sec |
| Sell at 3¢ | 2831 | 3% | -$10,145.16 | -87% | 49 sec |
| Sell at 5¢ | 1876 | 2% | -$9,973.85 | -85% | 63 sec |
| Sell at 10¢ | 1110 | 1% | -$9,571.15 | -82% | 66 sec |
| Sell at 25¢ | 600 | 1% | -$8,815.25 | -75% | 81 sec |
| Sell at 50¢ | 381 | 0% | -$7,935.50 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5778 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32015 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23445 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36034 | 94 | 1% | 0% | -61% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6364 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6358 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6353 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6343 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6341 | 25 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 6337 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6305 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6301 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6293 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3343 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3278 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3215 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2947 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2877 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2852 | 10 | 3% | 2% | -67% | -95% | -95% |
| NATGAS | 2794 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2772 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2772 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2685 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2409 | 12 | 3% | 1% | -54% | -91% | -91% |
| USDCAD | 2265 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1959 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 601 | 2 | 2% | 1% | -69% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49193 | 203 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 48095 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7596 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8586 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13830 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18694 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8227 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26647 | 80 | 4% | 2% | -65% | -89% | -88% |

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
| 12/30 7:14:48 PM | USDCAD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:32 PM | BNB | DOWN | 28 sec | +0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:32 PM | ETH | DOWN | 28 sec | +0.049% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:32 PM | GOLD | UP | 28 sec | — | 12¢ | ✅ Won | $13.85 |
| 12/30 7:14:32 PM | NEAR | DOWN | 28 sec | +0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:32 PM | XRP | DOWN | 28 sec | +0.039% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:32 PM | ZEC | DOWN | 28 sec | +0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:16 PM | GBPUSD | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:14:01 PM | BTC | UP | 58 sec | -0.149% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:14:01 PM | NATGAS | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:13:26 PM | AUDUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:13:26 PM | DOGE | DOWN | 1.6 min | +0.233% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:13:26 PM | HYPE | DOWN | 1.6 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:13:26 PM | SOL | DOWN | 1.6 min | +0.247% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:11:34 PM | BRENT | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:11:18 PM | WTI | DOWN | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:10:59 PM | EURUSD | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:09:56 PM | PLATINUM | DOWN | 5.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:59:31 PM | NATGAS | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:59:31 PM | SOL | DOWN | 28 sec | +0.087% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:59:31 PM | XRP | DOWN | 28 sec | +0.144% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:59:31 PM | ZEC | DOWN | 28 sec | +0.111% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:58:52 PM | BTC | DOWN | 68 sec | +0.172% | 0¢ | ❌ Lost | $0.00 |
| 12/30 6:58:52 PM | WTI | UP | 68 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:58:36 PM | BNB | DOWN | 84 sec | +0.172% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:58:36 PM | DOGE | DOWN | 84 sec | +0.231% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:58:21 PM | NEAR | DOWN | 1.6 min | +0.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 6:58:02 PM | AUDUSD | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:58:02 PM | BRENT | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 6:56:57 PM | GBPUSD | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
