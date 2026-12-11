# 15-Minute 1¢ Study

*Updated Fri Dec 11, 2:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5579 finished bets | 1% | $196.05 | +33% | +3.51¢ | $76.25 / $119.80 |

*Expect about **75 buys a day** (~$11.22/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5314 | $96.70 | +17% |
| Volatility model ≥ 2%, hold to the close | 10501 | -$40.55 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5579 | -$63.20 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78574 | 78504 | 284 (0%) | 1.07% | -$5,509.85 (-58%) | Hold to the close: -$5,509.85 (-58%) |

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
| Volatility model | 46062 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 46062 | 4.4% | 0.4% (181) | -680% | ❌ Worse |
| Mean-reversion model | 46062 | 7.9% | 0.4% (181) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46062 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10501 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5579 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3214 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8728 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5314 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3447 | 31 | +31% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18942 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13185 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8707 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46274 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18701 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13529 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78504 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,509.85 | -58% | — |
| Sell at 2¢ | 3279 | 4% | -$8,297.31 | -87% | 47 sec |
| Sell at 3¢ | 2195 | 3% | -$8,293.80 | -87% | 49 sec |
| Sell at 5¢ | 1475 | 2% | -$8,163.10 | -86% | 63 sec |
| Sell at 10¢ | 890 | 1% | -$7,871.95 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,273.67 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,607.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4268 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25624 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19368 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29231 | 72 | 1% | 0% | -64% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5173 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5164 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5158 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5152 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5147 | 23 | 5% | 2% | -42% | -86% | -86% |
| ETH | 5143 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5113 | 25 | 5% | 2% | -33% | -86% | -88% |
| XRP | 5113 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5111 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2736 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2723 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2673 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2429 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2382 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2336 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2289 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2280 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2264 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2201 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1874 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1761 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1386 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 637 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 628 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 608 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |
| USDMXN | 219 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39865 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38639 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6398 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7074 | 29 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 11130 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14786 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6871 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18107 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19246 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,218 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/11 2:14:12 PM | WTI | DOWN | 48 sec | — | 1¢ | ✅ Won | $14.00 |
| 12/11 2:14:12 PM | 30YRRATE | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:13:56 PM | AUDUSD | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:13:39 PM | EURUSD | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:13:39 PM | ZEC | DOWN | 80 sec | +0.397% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:13:22 PM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:13:06 PM | HYPE | DOWN | 1.9 min | +0.252% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:12:16 PM | COPPER | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:44 PM | SILVER | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:44 PM | USDMXN | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:28 PM | PLATINUM | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:10 PM | XRP | DOWN | 3.8 min | +0.312% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:10 PM | DOGE | DOWN | 3.8 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:10 PM | NEAR | DOWN | 3.8 min | +0.474% | 11¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:10 PM | GBPUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:10 PM | GOLD | DOWN | 3.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:11:10 PM | BNB | DOWN | 3.8 min | +0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:10:22 PM | BTC | DOWN | 4.6 min | +0.476% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:10:05 PM | ETH | DOWN | 4.9 min | +0.360% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:09:49 PM | SOL | DOWN | 5.2 min | +0.483% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:48 PM | 5YRRATE | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:48 PM | XRP | UP | 12 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:59:48 PM | BNB | DOWN | 12 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:59:48 PM | AUDUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:30 PM | 30YRRATE | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:30 PM | WTI | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:59:30 PM | HYPE | UP | 29 sec | -0.134% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 1:59:14 PM | EURUSD | UP | 45 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 1:58:58 PM | SOL | DOWN | 61 sec | +0.247% | 0¢ | ❌ Lost | $0.00 |
| 12/11 1:58:58 PM | NEAR | UP | 61 sec | -0.295% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
