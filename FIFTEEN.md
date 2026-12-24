# 15-Minute 1¢ Study

*Updated Thu Dec 24, 4:57 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6348 finished bets | 1% | $182.20 | +27% | +2.87¢ | $92.95 / $89.25 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6032 | $104.80 | +16% |
| Volatility model ≥ 2%, hold to the close | 11957 | -$44.30 | -3% |
| Momentum model ≥ 2%, hold to the close | 9904 | -$81.05 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90786 | 90697 | 341 (0%) | 1.07% | -$6,167.90 (-56%) | Hold to the close: -$6,167.90 (-56%) |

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
| Volatility model | 52593 | 4.5% | 0.4% (217) | -637% | ❌ Worse |
| Momentum model | 52593 | 4.4% | 0.4% (217) | -662% | ❌ Worse |
| Mean-reversion model | 52593 | 7.9% | 0.4% (217) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52593 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11957 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6348 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3677 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9904 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6032 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3918 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21715 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15141 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10001 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52851 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21602 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90697 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 341 | 0% | -$6,167.90 | -56% | — |
| Sell at 2¢ | 3868 | 4% | -$9,516.22 | -87% | 47 sec |
| Sell at 3¢ | 2583 | 3% | -$9,514.53 | -87% | 49 sec |
| Sell at 5¢ | 1717 | 2% | -$9,377.85 | -86% | 63 sec |
| Sell at 10¢ | 1021 | 1% | -$9,030.39 | -83% | 65 sec |
| Sell at 25¢ | 555 | 1% | -$8,334.85 | -76% | 80 sec |
| Sell at 50¢ | 353 | 0% | -$7,523.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5201 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29659 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22045 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33777 | 89 | 1% | 0% | -61% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5905 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5900 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5890 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5884 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5879 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5879 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5843 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5840 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5831 | 23 | 5% | 2% | -47% | -86% | -87% |
| WTI | 3125 | 11 | 4% | 2% | -56% | -78% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2608 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1752 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45845 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 44852 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7060 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7939 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12758 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17187 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7846 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 22005 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,346 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 4:43:03 PM | XRP | DOWN | 1.9 min | +0.222% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:41:55 PM | NEAR | DOWN | 3.1 min | +0.536% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:41:55 PM | ZEC | DOWN | 3.1 min | +1.010% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:41:36 PM | HYPE | DOWN | 3.4 min | +0.459% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:41:20 PM | BNB | DOWN | 3.6 min | +0.195% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:41:20 PM | ETH | DOWN | 3.6 min | +0.252% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:41:20 PM | SOL | DOWN | 3.6 min | +0.351% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:40:48 PM | BTC | DOWN | 4.2 min | +0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:40:48 PM | DOGE | DOWN | 4.2 min | +0.342% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:29:49 PM | BNB | UP | 10 sec | -0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:29:49 PM | DOGE | UP | 10 sec | +0.010% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:29:31 PM | BRENT | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:29:31 PM | HYPE | DOWN | 28 sec | +0.080% | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:29:15 PM | BTC | UP | 44 sec | -0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:29:15 PM | ETH | UP | 44 sec | -0.073% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:29:15 PM | SOL | UP | 44 sec | -0.079% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:28:59 PM | NEAR | UP | 61 sec | -0.004% | 3¢ | ❌ Lost | -$0.15 |
| 12/24 4:27:49 PM | XRP | UP | 2.2 min | -0.283% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:27:49 PM | ZEC | UP | 2.2 min | -0.779% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:37 PM | HYPE | DOWN | 23 sec | +0.019% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:37 PM | ZEC | DOWN | 23 sec | +0.096% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:21 PM | BNB | DOWN | 39 sec | +0.097% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:21 PM | NEAR | DOWN | 39 sec | +0.268% | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:13:20 PM | BTC | DOWN | 1.7 min | +0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:12:03 PM | DOGE | DOWN | 3.0 min | +0.453% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:11:47 PM | ETH | DOWN | 3.2 min | +0.220% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:11:47 PM | SOL | DOWN | 3.2 min | +0.390% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:11:47 PM | XRP | DOWN | 3.2 min | +0.408% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:59:56 PM | HYPE | UP | 4 sec | +0.024% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:55:44 PM | DOGE | DOWN | 4.2 min | +0.669% | 3¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
