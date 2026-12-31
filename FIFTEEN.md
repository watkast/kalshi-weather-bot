# 15-Minute 1¢ Study

*Updated Wed Dec 30, 8:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6847 finished bets | 1% | $142.20 | +19% | +2.08¢ | $107.95 / $34.25 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6464 | $74.70 | +11% |
| Momentum model ≥ 2%, hold to the close | 10623 | -$106.50 | -9% |
| Volatility model ≥ 2%, hold to the close | 12907 | -$115.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97434 | 97343 | 369 (0%) | 1.07% | -$6,552.45 (-56%) | Hold to the close: -$6,552.45 (-56%) |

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
| Volatility model | 56759 | 4.5% | 0.4% (231) | -636% | ❌ Worse |
| Momentum model | 56759 | 4.4% | 0.4% (231) | -659% | ❌ Worse |
| Mean-reversion model | 56759 | 7.9% | 0.4% (231) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56759 | 231 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12907 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6847 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3958 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10623 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6464 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4194 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23473 | 146 | -31% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16407 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10821 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57018 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23012 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17313 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97343 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 369 | 0% | -$6,552.45 | -56% | — |
| Sell at 2¢ | 4225 | 4% | -$10,171.95 | -87% | 47 sec |
| Sell at 3¢ | 2832 | 3% | -$10,151.97 | -87% | 49 sec |
| Sell at 5¢ | 1877 | 2% | -$9,980.40 | -85% | 63 sec |
| Sell at 10¢ | 1111 | 1% | -$9,577.04 | -82% | 66 sec |
| Sell at 25¢ | 601 | 1% | -$8,819.14 | -75% | 81 sec |
| Sell at 50¢ | 382 | 0% | -$7,935.95 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5788 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 32035 | 163 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23459 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36045 | 94 | 1% | 0% | -61% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6367 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6360 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6356 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6346 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6343 | 25 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 6339 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6307 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6304 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6296 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3345 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3281 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3218 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2950 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2880 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2854 | 10 | 3% | 2% | -67% | -95% | -95% |
| NATGAS | 2795 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2774 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2774 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2688 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2411 | 12 | 3% | 1% | -54% | -91% | -91% |
| USDCAD | 2267 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1961 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 603 | 2 | 2% | 1% | -69% | -82% | -82% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49204 | 203 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 48139 | 166 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7597 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8587 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13834 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18709 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8229 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26702 | 81 | 4% | 2% | -65% | -89% | -88% |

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
| 12/30 7:59:17 PM | NEAR | UP | 43 sec | -0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:58:44 PM | DOGE | DOWN | 75 sec | +0.207% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:58:25 PM | ZEC | UP | 1.6 min | -0.325% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:57:53 PM | BTC | DOWN | 2.1 min | +0.229% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:57:53 PM | HYPE | DOWN | 2.1 min | +0.265% | 82¢ | ✅ Won | $13.85 |
| 12/30 7:57:53 PM | WTI | DOWN | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:57:37 PM | BRENT | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:57:37 PM | USDCAD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:55:36 PM | ETH | DOWN | 4.4 min | +0.310% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 7:55:36 PM | XRP | DOWN | 4.4 min | +0.312% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 7:55:21 PM | COPPER | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:55:21 PM | GBPUSD | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:54:11 PM | SOL | DOWN | 5.8 min | +0.407% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:53:38 PM | BNB | DOWN | 6.3 min | +0.379% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:53:38 PM | EURUSD | DOWN | 6.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:53:22 PM | GOLD | DOWN | 6.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:52:50 PM | AUDUSD | DOWN | 7.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:52:50 PM | PLATINUM | DOWN | 7.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:52:50 PM | SILVER | DOWN | 7.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:51:59 PM | USDMXN | UP | 8.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:51:44 PM | PALLADIUM | DOWN | 8.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:44:45 PM | ETH | UP | 15 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:44:45 PM | GOLD | DOWN | 15 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:44:45 PM | USDJPY | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:44:45 PM | ZEC | UP | 15 sec | -0.335% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:43:52 PM | AUDUSD | DOWN | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:43:52 PM | BNB | DOWN | 68 sec | +0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:43:52 PM | USDCAD | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:43:52 PM | USDMXN | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:43:36 PM | BTC | UP | 84 sec | -0.146% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
