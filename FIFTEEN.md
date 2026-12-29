# 15-Minute 1¢ Study

*Updated Tue Dec 29, 7:32 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6746 finished bets | 1% | $152.55 | +21% | +2.26¢ | $113.50 / $39.05 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6371 | $70.00 | +10% |
| Momentum model ≥ 2%, hold to the close | 10468 | -$103.40 | -9% |
| Volatility model ≥ 2%, hold to the close | 12700 | -$104.65 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95369 | 95280 | 360 (0%) | 1.07% | -$6,428.70 (-56%) | Hold to the close: -$6,428.70 (-56%) |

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
| Volatility model | 55801 | 4.5% | 0.4% (226) | -641% | ❌ Worse |
| Momentum model | 55801 | 4.4% | 0.4% (226) | -665% | ❌ Worse |
| Mean-reversion model | 55801 | 7.9% | 0.4% (226) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55801 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12700 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6746 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3904 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10468 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6371 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4141 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23048 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16087 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10614 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56060 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22410 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16810 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95280 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 360 | 0% | -$6,428.70 | -56% | — |
| Sell at 2¢ | 4130 | 4% | -$9,946.90 | -87% | 47 sec |
| Sell at 3¢ | 2775 | 3% | -$9,924.45 | -87% | 49 sec |
| Sell at 5¢ | 1838 | 2% | -$9,784.00 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,389.35 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,661.04 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,809.70 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5575 | 23 | 11% | 4% | -61% | -81% | -82% |
| 2–5 min | 31320 | 157 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 23036 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35334 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6259 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6255 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6250 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6238 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6237 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6233 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6204 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6195 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6189 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3266 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3200 | 11 | 6% | 2% | -57% | -83% | -83% |
| SILVER | 3140 | 14 | 6% | 3% | -46% | -83% | -80% |
| PLATINUM | 2865 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2811 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2787 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2723 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2714 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2706 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2618 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2335 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2194 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1884 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 818 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 791 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 779 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 699 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 551 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48166 | 198 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47114 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7503 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8480 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13632 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18314 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8069 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22178 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,613 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 7:29:59 AM | BRENT | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:29:59 AM | GBPUSD | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:29:59 AM | PALLADIUM | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:29:59 AM | PLATINUM | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:29:59 AM | USDJPY | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:29:59 AM | USDMXN | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:29:43 AM | HYPE | UP | 17 sec | -0.140% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:29:26 AM | GOLD | UP | 33 sec | — | 8¢ | ✅ Won | $13.85 |
| 12/29 7:29:26 AM | SILVER | UP | 33 sec | — | 7¢ | ✅ Won | $14.00 |
| 12/29 7:29:26 AM | ZEC | DOWN | 33 sec | +0.076% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:28:54 AM | AUDUSD | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:28:54 AM | BTC | DOWN | 65 sec | +0.158% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:28:54 AM | NEAR | DOWN | 65 sec | +0.207% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:27:14 AM | ETH | DOWN | 2.8 min | +0.240% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:26:42 AM | BNB | DOWN | 3.3 min | +0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:26:42 AM | SOL | DOWN | 3.3 min | +0.282% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:26:42 AM | XRP | DOWN | 3.3 min | +0.239% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:26:11 AM | NATGAS | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:25:55 AM | DOGE | DOWN | 4.1 min | +0.308% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:59 AM | ETH | UP | 0 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:59 AM | GOLD | DOWN | 0 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:59 AM | NATGAS | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:43 AM | BTC | DOWN | 17 sec | +0.006% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:26 AM | DOGE | UP | 33 sec | -0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:26 AM | SOL | UP | 33 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:14:10 AM | 10YRRATE | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:10 AM | COPPER | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:10 AM | GBPUSD | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:14:10 AM | XRP | UP | 49 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:13:54 AM | PALLADIUM | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
