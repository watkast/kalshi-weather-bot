# 15-Minute 1¢ Study

*Updated Tue Dec 29, 7:10 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6744 finished bets | 1% | $152.70 | +21% | +2.26¢ | $113.65 / $39.05 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6371 | $70.00 | +10% |
| Momentum model ≥ 2%, hold to the close | 10468 | -$103.40 | -9% |
| Volatility model ≥ 2%, hold to the close | 12698 | -$104.50 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95327 | 95238 | 358 (0%) | 1.07% | -$6,452.05 (-56%) | Hold to the close: -$6,452.05 (-56%) |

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
| Volatility model | 55784 | 4.5% | 0.4% (226) | -641% | ❌ Worse |
| Momentum model | 55784 | 4.4% | 0.4% (226) | -665% | ❌ Worse |
| Mean-reversion model | 55784 | 7.9% | 0.4% (226) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55784 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12698 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6744 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3903 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10468 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6371 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4141 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23040 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16082 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10611 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56043 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22396 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16799 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95238 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 358 | 0% | -$6,452.05 | -56% | — |
| Sell at 2¢ | 4128 | 4% | -$9,942.77 | -87% | 47 sec |
| Sell at 3¢ | 2773 | 3% | -$9,920.58 | -87% | 49 sec |
| Sell at 5¢ | 1836 | 2% | -$9,780.65 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,412.70 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,684.39 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,833.05 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5575 | 23 | 11% | 4% | -61% | -81% | -82% |
| 2–5 min | 31309 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23025 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35314 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6257 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6254 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6248 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6236 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6235 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6231 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6202 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6193 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6187 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3265 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3198 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3138 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2863 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2810 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2785 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2721 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2713 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2704 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2616 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2333 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2193 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1882 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 818 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 790 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 778 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 699 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 550 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48153 | 196 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 47085 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7500 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8477 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13628 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18307 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8069 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22136 | 100 | 5% | 2% | -48% | -87% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,614 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 6:59:58 AM | EURUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:32 AM | GOLD | UP | 88 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | 5YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | DOGE | DOWN | 1.7 min | +0.232% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | SOL | DOWN | 1.7 min | +0.171% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:16 AM | ZEC | DOWN | 1.7 min | +0.355% | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:58:00 AM | 10YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:00 AM | 2YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:00 AM | 30YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:58:00 AM | AUDUSD | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:57:45 AM | BNB | DOWN | 2.2 min | +0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:57:45 AM | ETH | DOWN | 2.2 min | +0.171% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:57:45 AM | HYPE | DOWN | 2.2 min | +0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:57:45 AM | USDCAD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:57:45 AM | XRP | DOWN | 2.2 min | +0.146% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:57:27 AM | NEAR | UP | 2.5 min | -0.470% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:56:55 AM | SILVER | UP | 3.1 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:55:16 AM | BTC | DOWN | 4.7 min | +0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:44:48 AM | COPPER | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:44:31 AM | NEAR | UP | 28 sec | -0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:43:59 AM | PLATINUM | UP | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:43 AM | BTC | UP | 77 sec | -0.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:43 AM | HYPE | UP | 77 sec | -0.187% | 0¢ | ❌ Lost | $0.00 |
| 12/29 6:43:43 AM | SOL | UP | 77 sec | -0.157% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:43 AM | XRP | UP | 77 sec | -0.173% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:26 AM | BNB | UP | 1.6 min | -0.118% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:26 AM | ETH | UP | 1.6 min | -0.188% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:26 AM | GBPUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 6:43:26 AM | ZEC | UP | 1.6 min | -0.343% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
