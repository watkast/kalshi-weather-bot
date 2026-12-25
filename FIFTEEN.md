# 15-Minute 1¢ Study

*Updated Fri Dec 25, 1:33 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6399 finished bets | 1% | $176.95 | +26% | +2.77¢ | $90.70 / $86.25 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6081 | $100.00 | +16% |
| Volatility model ≥ 2%, hold to the close | 12074 | -$57.95 | -4% |
| Momentum model ≥ 2%, hold to the close | 9988 | -$90.65 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91465 | 91376 | 343 (0%) | 1.07% | -$6,211.30 (-56%) | Hold to the close: -$6,211.30 (-56%) |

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
| Volatility model | 53165 | 4.5% | 0.4% (218) | -636% | ❌ Worse |
| Momentum model | 53165 | 4.4% | 0.4% (218) | -661% | ❌ Worse |
| Mean-reversion model | 53165 | 7.9% | 0.4% (218) | -779% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53165 | 218 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12074 | 98 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6399 | 62 | +26% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3706 | 39 | +57% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9988 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6081 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3952 | 35 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21935 | 143 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15294 | 117 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10092 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53423 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21709 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91376 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 343 | 0% | -$6,211.30 | -56% | — |
| Sell at 2¢ | 3903 | 4% | -$9,564.52 | -87% | 47 sec |
| Sell at 3¢ | 2606 | 3% | -$9,562.96 | -87% | 49 sec |
| Sell at 5¢ | 1732 | 2% | -$9,425.50 | -86% | 63 sec |
| Sell at 10¢ | 1030 | 1% | -$9,076.00 | -82% | 66 sec |
| Sell at 25¢ | 560 | 1% | -$8,375.70 | -76% | 80 sec |
| Sell at 50¢ | 356 | 0% | -$7,560.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5238 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29901 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22188 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34034 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5966 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5964 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5956 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5949 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5942 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5942 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5906 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5903 | 31 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5895 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3166 | 11 | 4% | 2% | -56% | -79% | -80% |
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
| BRENT | 1787 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46169 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45207 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7129 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8017 | 33 | 3% | 1% | -31% | -89% | -89% |
| 0.1–0.2% | 12892 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17433 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7891 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22092 | 108 | 5% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,413 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 1:29:45 PM | BNB | UP | 14 sec | -0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/25 1:29:45 PM | NATGAS | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 1:29:29 PM | NEAR | UP | 30 sec | -0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/25 1:29:15 PM | DOGE | UP | 45 sec | -0.090% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 1:28:55 PM | SOL | DOWN | 64 sec | +0.073% | 10¢ | ❌ Lost | -$0.15 |
| 12/25 1:28:07 PM | BTC | DOWN | 1.9 min | +0.132% | 94¢ | ✅ Won | $13.85 |
| 12/25 1:27:13 PM | ETH | DOWN | 2.8 min | +0.128% | 64¢ | ❌ Lost | -$0.15 |
| 12/25 1:26:58 PM | XRP | DOWN | 3.0 min | +0.197% | 5¢ | ❌ Lost | -$0.15 |
| 12/25 1:26:21 PM | ZEC | DOWN | 3.6 min | +0.534% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:25:27 PM | HYPE | DOWN | 4.5 min | +0.274% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:14:18 PM | ZEC | UP | 41 sec | -0.085% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:14:02 PM | NEAR | UP | 58 sec | -0.189% | 0¢ | ❌ Lost | $0.00 |
| 12/25 1:13:07 PM | ETH | UP | 1.9 min | -0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/25 1:12:52 PM | BTC | UP | 2.1 min | -0.150% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 1:12:52 PM | HYPE | UP | 2.1 min | -0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/25 1:12:52 PM | WTI | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 1:12:52 PM | XRP | UP | 2.1 min | -0.209% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:11:55 PM | BNB | UP | 3.1 min | -0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:11:55 PM | SOL | UP | 3.1 min | -0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:11:38 PM | BRENT | DOWN | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 1:11:38 PM | DOGE | UP | 3.4 min | -0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 12:59:54 PM | BTC | DOWN | 6 sec | +0.019% | 0¢ | ❌ Lost | $0.00 |
| 12/25 12:59:54 PM | WTI | DOWN | 6 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/25 12:59:54 PM | XRP | UP | 6 sec | -0.049% | 0¢ | ❌ Lost | $0.00 |
| 12/25 12:59:30 PM | BNB | UP | 29 sec | -0.071% | 0¢ | ❌ Lost | $0.00 |
| 12/25 12:59:30 PM | DOGE | DOWN | 29 sec | +0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/25 12:59:30 PM | ETH | DOWN | 29 sec | +0.024% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 12:59:30 PM | HYPE | DOWN | 29 sec | +0.037% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 12:59:30 PM | NEAR | DOWN | 29 sec | +0.018% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 12:59:30 PM | SOL | UP | 29 sec | -0.017% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
