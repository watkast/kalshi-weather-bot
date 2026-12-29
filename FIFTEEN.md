# 15-Minute 1¢ Study

*Updated Tue Dec 29, 3:05 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6733 finished bets | 1% | $153.30 | +21% | +2.28¢ | $114.10 / $39.20 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6359 | $70.75 | +11% |
| Momentum model ≥ 2%, hold to the close | 10445 | -$101.15 | -9% |
| Volatility model ≥ 2%, hold to the close | 12669 | -$101.65 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94997 | 94908 | 357 (0%) | 1.07% | -$6,426.75 (-56%) | Hold to the close: -$6,426.75 (-56%) |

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
| Volatility model | 55645 | 4.5% | 0.4% (226) | -640% | ❌ Worse |
| Momentum model | 55645 | 4.4% | 0.4% (226) | -664% | ❌ Worse |
| Mean-reversion model | 55645 | 7.9% | 0.4% (226) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55645 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12669 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6733 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3895 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10445 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6359 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4132 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22992 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16050 | 119 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10592 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55904 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22312 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16692 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94908 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 357 | 0% | -$6,426.75 | -56% | — |
| Sell at 2¢ | 4106 | 4% | -$9,909.19 | -87% | 47 sec |
| Sell at 3¢ | 2757 | 3% | -$9,887.52 | -87% | 49 sec |
| Sell at 5¢ | 1823 | 2% | -$9,749.80 | -85% | 63 sec |
| Sell at 10¢ | 1076 | 1% | -$9,385.19 | -82% | 66 sec |
| Sell at 25¢ | 583 | 1% | -$8,655.02 | -76% | 80 sec |
| Sell at 50¢ | 371 | 0% | -$7,800.50 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5533 | 22 | 11% | 4% | -62% | -81% | -83% |
| 2–5 min | 31202 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22943 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35215 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6241 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6239 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6233 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6220 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6220 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6215 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6187 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6177 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6172 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3256 | 12 | 4% | 2% | -54% | -79% | -79% |
| GOLD | 3188 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3125 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2851 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2797 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2773 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2711 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2704 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2692 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2606 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2321 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2181 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1871 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 805 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 768 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 543 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47955 | 195 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46953 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7483 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8451 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13575 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18267 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8066 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23694 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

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
| 12/29 2:59:50 AM | BNB | DOWN | 10 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:59:50 AM | BRENT | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:50 AM | COPPER | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:50 AM | PLATINUM | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:50 AM | WTI | UP | 10 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:32 AM | BTC | DOWN | 28 sec | +0.021% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:00 AM | HYPE | UP | 60 sec | -0.106% | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:59:00 AM | SILVER | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:58:45 AM | USDCAD | DOWN | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:58:45 AM | USDJPY | DOWN | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:41 AM | ETH | DOWN | 2.3 min | +0.109% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:41 AM | SOL | DOWN | 2.3 min | +0.168% | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:57:41 AM | USDMXN | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:23 AM | NATGAS | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:23 AM | XRP | DOWN | 2.6 min | +0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:23 AM | ZEC | DOWN | 2.6 min | +0.290% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:07 AM | DOGE | DOWN | 2.9 min | +0.201% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:56:51 AM | PALLADIUM | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:55:46 AM | NEAR | DOWN | 4.2 min | +0.284% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:55:30 AM | GBPUSD | UP | 4.5 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/29 2:54:27 AM | EURUSD | UP | 5.5 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/29 2:44:42 AM | 5YRRATE | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:44:42 AM | USDCAD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:43:51 AM | HYPE | UP | 69 sec | -0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:43:51 AM | WTI | DOWN | 69 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:43:19 AM | 30YRRATE | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:43:03 AM | PLATINUM | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:42:30 AM | COPPER | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:42:14 AM | BRENT | DOWN | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:41:58 AM | GBPUSD | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
