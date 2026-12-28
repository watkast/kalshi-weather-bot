# 15-Minute 1¢ Study

*Updated Mon Dec 28, 10:05 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6696 finished bets | 1% | $142.90 | +20% | +2.13¢ | $102.05 / $40.85 |

*Expect about **73 buys a day** (~$10.99/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6325 | $73.90 | +11% |
| Volatility model ≥ 2%, hold to the close | 12592 | -$106.50 | -7% |
| Momentum model ≥ 2%, hold to the close | 10379 | -$107.65 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94121 | 94032 | 353 (0%) | 1.07% | -$6,374.45 (-56%) | Hold to the close: -$6,374.45 (-56%) |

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
| Volatility model | 55258 | 4.5% | 0.4% (224) | -641% | ❌ Worse |
| Momentum model | 55258 | 4.4% | 0.4% (224) | -665% | ❌ Worse |
| Mean-reversion model | 55258 | 7.9% | 0.4% (224) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55258 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12592 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6696 | 62 | +20% | -74% | -73% | -69% |
| Volatility model ≥ 10% | 3873 | 39 | +50% | -66% | -66% | -62% |
| Momentum model ≥ 2% | 10379 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6325 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4110 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22845 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15948 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10535 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55517 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22049 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16466 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94032 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 353 | 0% | -$6,374.45 | -56% | — |
| Sell at 2¢ | 4050 | 4% | -$9,815.45 | -87% | 47 sec |
| Sell at 3¢ | 2719 | 3% | -$9,808.04 | -87% | 49 sec |
| Sell at 5¢ | 1801 | 2% | -$9,669.80 | -85% | 63 sec |
| Sell at 10¢ | 1065 | 1% | -$9,319.30 | -82% | 66 sec |
| Sell at 25¢ | 579 | 1% | -$8,587.96 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,740.45 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5465 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30893 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22780 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34879 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6199 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6194 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6187 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6177 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6176 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6175 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6143 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6136 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6130 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3224 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3158 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3088 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2815 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2770 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2740 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2677 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2671 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2660 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2572 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2287 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2149 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1844 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 774 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 523 | 1 | 2% | 1% | -82% | -80% | -79% |
| INX | 328 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47527 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46505 | 160 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7429 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8389 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13478 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18118 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8041 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 21887 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,654 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 9:59:27 AM | 10YRRATE | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:59:27 AM | COPPER | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:59:27 AM | WTI | UP | 32 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:59:11 AM | GOLD | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:58:39 AM | ZEC | DOWN | 81 sec | +0.217% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:58:04 AM | GBPUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:58:04 AM | HYPE | DOWN | 1.9 min | +0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:58:04 AM | NEAR | DOWN | 1.9 min | +0.353% | 1¢ | ❌ Lost | $0.00 |
| 12/28 9:57:32 AM | ETH | DOWN | 2.5 min | +0.123% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:57:32 AM | XRP | DOWN | 2.5 min | +0.185% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:57:17 AM | BTC | DOWN | 2.7 min | +0.219% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:56:50 AM | BNB | DOWN | 3.2 min | +0.111% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:56:50 AM | DOGE | DOWN | 3.2 min | +0.245% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:56:50 AM | INX | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:56:34 AM | NATGAS | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:55:10 AM | USDMXN | UP | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:53:37 AM | SOL | DOWN | 6.4 min | +0.446% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:44:45 AM | DOGE | UP | 14 sec | -0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:44:45 AM | NATGAS | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:44:29 AM | BNB | UP | 30 sec | -0.140% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:44:29 AM | NEAR | UP | 30 sec | -0.123% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:44:29 AM | SOL | UP | 30 sec | -0.082% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:44:29 AM | XRP | UP | 30 sec | -0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:44:13 AM | BTC | UP | 47 sec | -0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:44:13 AM | ETH | UP | 47 sec | -0.081% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:44:13 AM | USDMXN | UP | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:44:13 AM | WTI | UP | 47 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:43:57 AM | BRENT | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:43:57 AM | ZEC | UP | 63 sec | -0.216% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:43:03 AM | PLATINUM | UP | 1.9 min | — | 14¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
