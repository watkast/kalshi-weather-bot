# 15-Minute 1¢ Study

*Updated Mon Dec 28, 10:46 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6728 finished bets | 1% | $153.90 | +21% | +2.29¢ | $114.40 / $39.50 |

*Expect about **73 buys a day** (~$10.98/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6355 | $71.20 | +11% |
| Momentum model ≥ 2%, hold to the close | 10435 | -$99.95 | -8% |
| Volatility model ≥ 2%, hold to the close | 12661 | -$100.60 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94841 | 94752 | 357 (0%) | 1.07% | -$6,406.95 (-56%) | Hold to the close: -$6,406.95 (-56%) |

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
| Volatility model | 55576 | 4.5% | 0.4% (226) | -639% | ❌ Worse |
| Momentum model | 55576 | 4.4% | 0.4% (226) | -663% | ❌ Worse |
| Mean-reversion model | 55576 | 7.9% | 0.4% (226) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55576 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12661 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6728 | 63 | +21% | -74% | -73% | -69% |
| Volatility model ≥ 10% | 3893 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10435 | 77 | -8% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6355 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4129 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22970 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16033 | 119 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10580 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55835 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22260 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16657 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94752 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 357 | 0% | -$6,406.95 | -56% | — |
| Sell at 2¢ | 4098 | 4% | -$9,891.47 | -87% | 47 sec |
| Sell at 3¢ | 2752 | 3% | -$9,869.67 | -87% | 49 sec |
| Sell at 5¢ | 1820 | 2% | -$9,731.95 | -85% | 63 sec |
| Sell at 10¢ | 1076 | 1% | -$9,365.39 | -82% | 66 sec |
| Sell at 25¢ | 583 | 1% | -$8,635.22 | -76% | 80 sec |
| Sell at 50¢ | 371 | 0% | -$7,780.70 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5519 | 22 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 31133 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22908 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35177 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6233 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6232 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6225 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6213 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6212 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6207 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6179 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6170 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6164 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3250 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3183 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3118 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2843 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2792 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2766 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2704 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2698 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2688 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2598 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2316 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2174 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1866 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 538 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47865 | 195 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46887 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7476 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8444 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13552 | 50 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18240 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8061 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26083 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,640 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 10:44:56 PM | BRENT | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:44:56 PM | ETH | UP | 4 sec | +0.016% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:44:56 PM | EURUSD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:44:56 PM | WTI | UP | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:44:25 PM | BNB | DOWN | 35 sec | +0.009% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:44:25 PM | HYPE | DOWN | 35 sec | +0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:44:09 PM | ZEC | DOWN | 51 sec | +0.103% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:43:53 PM | SILVER | UP | 67 sec | — | 2¢ | ✅ Won | $13.85 |
| 12/28 10:43:14 PM | AUDUSD | UP | 1.8 min | — | 6¢ | ✅ Won | $13.85 |
| 12/28 10:43:14 PM | USDCAD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:42:58 PM | NATGAS | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:42:58 PM | PLATINUM | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:42:58 PM | XRP | UP | 2.0 min | -0.260% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:42:11 PM | ETH | DOWN | 2.8 min | +0.129% | 99¢ | ✅ Won | $13.85 |
| 12/28 10:41:01 PM | BTC | DOWN | 4.0 min | +0.216% | 14¢ | ❌ Lost | -$0.15 |
| 12/28 10:40:45 PM | DOGE | DOWN | 4.2 min | +0.267% | 4¢ | ❌ Lost | -$0.15 |
| 12/28 10:40:45 PM | NEAR | DOWN | 4.2 min | +0.581% | 2¢ | ❌ Lost | -$0.15 |
| 12/28 10:40:13 PM | SOL | DOWN | 4.8 min | +0.265% | 4¢ | ❌ Lost | -$0.15 |
| 12/28 10:40:13 PM | USDJPY | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:39:24 PM | COPPER | UP | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:48 PM | ETH | DOWN | 12 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:48 PM | EURUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:48 PM | WTI | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:33 PM | BNB | UP | 27 sec | -0.043% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:33 PM | HYPE | DOWN | 27 sec | +0.043% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:33 PM | NEAR | UP | 27 sec | -0.040% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:33 PM | SOL | DOWN | 27 sec | +0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:33 PM | XRP | UP | 27 sec | -0.065% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:13 PM | BTC | UP | 47 sec | -0.058% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:13 PM | GBPUSD | UP | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
