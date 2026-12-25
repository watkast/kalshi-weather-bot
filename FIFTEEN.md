# 15-Minute 1¢ Study

*Updated Fri Dec 25, 4:22 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6413 finished bets | 1% | $175.30 | +25% | +2.73¢ | $90.10 / $85.20 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6093 | $98.65 | +15% |
| Volatility model ≥ 2%, hold to the close | 12106 | -$48.00 | -3% |
| Momentum model ≥ 2%, hold to the close | 10009 | -$93.05 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91569 | 91480 | 344 (0%) | 1.07% | -$6,209.00 (-56%) | Hold to the close: -$6,209.00 (-56%) |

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
| Volatility model | 53259 | 4.5% | 0.4% (219) | -635% | ❌ Worse |
| Momentum model | 53259 | 4.4% | 0.4% (219) | -660% | ❌ Worse |
| Mean-reversion model | 53259 | 7.9% | 0.4% (219) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53259 | 219 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12106 | 99 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6413 | 62 | +25% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3712 | 39 | +57% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 10009 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6093 | 53 | +15% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3958 | 35 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21986 | 144 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15328 | 118 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10112 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53517 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21719 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91480 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 344 | 0% | -$6,209.00 | -56% | — |
| Sell at 2¢ | 3913 | 4% | -$9,573.62 | -87% | 47 sec |
| Sell at 3¢ | 2612 | 3% | -$9,572.32 | -87% | 49 sec |
| Sell at 5¢ | 1736 | 2% | -$9,434.60 | -86% | 63 sec |
| Sell at 10¢ | 1033 | 1% | -$9,083.77 | -82% | 66 sec |
| Sell at 25¢ | 562 | 1% | -$8,380.78 | -76% | 80 sec |
| Sell at 50¢ | 358 | 0% | -$7,558.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5250 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29941 | 152 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22212 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34062 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5976 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5974 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5967 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5960 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5952 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5952 | 27 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5916 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5914 | 32 | 5% | 2% | -24% | -86% | -87% |
| NEAR | 5906 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3170 | 11 | 4% | 2% | -56% | -79% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2639 | 11 | 3% | 1% | -61% | -81% | -80% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1793 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46211 | 187 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45269 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7141 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8026 | 33 | 3% | 1% | -31% | -89% | -89% |
| 0.1–0.2% | 12905 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17477 | 83 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7907 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22196 | 109 | 5% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,429 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 4:14:40 PM | HYPE | UP | 19 sec | -0.092% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 4:13:46 PM | BTC | DOWN | 73 sec | +0.193% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:11:19 PM | NEAR | DOWN | 3.7 min | +0.472% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:11:19 PM | ZEC | DOWN | 3.7 min | +0.588% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:11:07 PM | BNB | DOWN | 3.9 min | +0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:10:49 PM | DOGE | DOWN | 4.2 min | +0.393% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:10:49 PM | ETH | DOWN | 4.2 min | +0.414% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:10:49 PM | SOL | DOWN | 4.2 min | +0.385% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 4:10:33 PM | XRP | DOWN | 4.4 min | +0.368% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:59:54 PM | NEAR | DOWN | 6 sec | +0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:59:40 PM | BTC | DOWN | 20 sec | +0.097% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:59:24 PM | HYPE | DOWN | 36 sec | +0.018% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:58:51 PM | BNB | UP | 68 sec | -0.130% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:58:51 PM | ZEC | UP | 68 sec | -0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:58:35 PM | DOGE | UP | 84 sec | -0.229% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:58:35 PM | XRP | UP | 84 sec | -0.208% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:58:09 PM | ETH | UP | 1.9 min | -0.240% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:58:09 PM | SOL | UP | 1.9 min | -0.254% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:44:49 PM | ETH | DOWN | 11 sec | +0.101% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:44:33 PM | SOL | DOWN | 27 sec | +0.088% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 3:44:17 PM | HYPE | UP | 43 sec | -0.122% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:44:17 PM | ZEC | UP | 43 sec | -0.259% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:43:28 PM | BNB | DOWN | 1.5 min | +0.064% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:43:28 PM | NEAR | UP | 1.5 min | -0.315% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 3:29:09 PM | DOGE | UP | 50 sec | -0.508% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:28:53 PM | BNB | UP | 66 sec | -0.286% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:28:53 PM | BTC | UP | 66 sec | -0.630% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 3:28:53 PM | SOL | UP | 66 sec | -0.481% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:28:53 PM | XRP | UP | 66 sec | -0.572% | 0¢ | ❌ Lost | $0.00 |
| 12/25 3:28:53 PM | ZEC | UP | 66 sec | -1.019% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
