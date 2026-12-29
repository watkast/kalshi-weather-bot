# 15-Minute 1¢ Study

*Updated Tue Dec 29, 8:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6748 finished bets | 1% | $152.40 | +21% | +2.26¢ | $113.35 / $39.05 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6374 | $69.70 | +10% |
| Momentum model ≥ 2%, hold to the close | 10471 | -$103.70 | -9% |
| Volatility model ≥ 2%, hold to the close | 12705 | -$105.10 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95409 | 95320 | 360 (0%) | 1.07% | -$6,433.80 (-56%) | Hold to the close: -$6,433.80 (-56%) |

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
| Volatility model | 55817 | 4.5% | 0.4% (226) | -641% | ❌ Worse |
| Momentum model | 55817 | 4.4% | 0.4% (226) | -665% | ❌ Worse |
| Mean-reversion model | 55817 | 7.9% | 0.4% (226) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55817 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12705 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6748 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3905 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10471 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6374 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4142 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23057 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16094 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10617 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56076 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22423 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16821 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95320 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 360 | 0% | -$6,433.80 | -56% | — |
| Sell at 2¢ | 4132 | 4% | -$9,951.48 | -87% | 47 sec |
| Sell at 3¢ | 2776 | 3% | -$9,929.16 | -87% | 49 sec |
| Sell at 5¢ | 1839 | 2% | -$9,788.45 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,394.45 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,666.14 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,814.80 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5580 | 23 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 31328 | 157 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 23049 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35348 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6261 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6257 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6252 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6239 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6239 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6234 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6206 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6197 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6191 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3267 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3202 | 11 | 6% | 2% | -57% | -83% | -84% |
| SILVER | 3142 | 14 | 6% | 3% | -46% | -83% | -80% |
| PLATINUM | 2867 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2813 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2789 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2724 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2716 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2706 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2620 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2337 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2196 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1885 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 818 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 791 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 780 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 700 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 552 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48190 | 198 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47130 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7505 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8482 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13637 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18319 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8071 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22218 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,611 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 7:59:58 AM | COPPER | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:58 AM | DOGE | UP | 1 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:59:58 AM | SILVER | UP | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:59:42 AM | BRENT | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:42 AM | WTI | UP | 18 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:24 AM | SOL | DOWN | 35 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:59:08 AM | NATGAS | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:08 AM | NEAR | UP | 51 sec | -0.268% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:59:08 AM | USDCAD | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:08 AM | XRP | DOWN | 51 sec | +0.053% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:52 AM | GOLD | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:52 AM | HYPE | DOWN | 67 sec | +0.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:36 AM | ETH | DOWN | 84 sec | +0.180% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:36 AM | EURUSD | UP | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:36 AM | ZEC | DOWN | 84 sec | +0.503% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:16 AM | AUDUSD | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:00 AM | BNB | DOWN | 2.0 min | +0.198% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:57:44 AM | BTC | DOWN | 2.2 min | +0.271% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:57:44 AM | GBPUSD | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:57:44 AM | PALLADIUM | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:55:33 AM | PLATINUM | UP | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:54:12 AM | USDMXN | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:44:44 AM | 2YRRATE | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:44:44 AM | XRP | DOWN | 15 sec | +0.026% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:44:28 AM | HYPE | DOWN | 31 sec | +0.123% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:44:12 AM | ETH | UP | 47 sec | -0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:43:39 AM | 5YRRATE | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:43:39 AM | NEAR | DOWN | 80 sec | +0.408% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:43:39 AM | SOL | DOWN | 80 sec | +0.231% | 3¢ | ❌ Lost | -$0.15 |
| 12/29 7:43:23 AM | BTC | UP | 1.6 min | -0.208% | 7¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
