# 15-Minute 1¢ Study

*Updated Tue Dec 29, 12:22 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6732 finished bets | 1% | $153.45 | +21% | +2.28¢ | $114.10 / $39.35 |

*Expect about **73 buys a day** (~$10.98/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6359 | $70.75 | +11% |
| Momentum model ≥ 2%, hold to the close | 10443 | -$100.85 | -9% |
| Volatility model ≥ 2%, hold to the close | 12666 | -$101.20 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94954 | 94865 | 357 (0%) | 1.07% | -$6,420.75 (-56%) | Hold to the close: -$6,420.75 (-56%) |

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
| Volatility model | 55627 | 4.5% | 0.4% (226) | -640% | ❌ Worse |
| Momentum model | 55627 | 4.4% | 0.4% (226) | -664% | ❌ Worse |
| Mean-reversion model | 55627 | 7.9% | 0.4% (226) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55627 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12666 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6732 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3895 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10443 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6359 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4132 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22982 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16044 | 119 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10588 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55886 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22297 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16682 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94865 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 357 | 0% | -$6,420.75 | -56% | — |
| Sell at 2¢ | 4103 | 4% | -$9,903.97 | -87% | 47 sec |
| Sell at 3¢ | 2756 | 3% | -$9,881.91 | -87% | 49 sec |
| Sell at 5¢ | 1822 | 2% | -$9,744.45 | -85% | 63 sec |
| Sell at 10¢ | 1076 | 1% | -$9,379.19 | -82% | 66 sec |
| Sell at 25¢ | 583 | 1% | -$8,649.02 | -76% | 80 sec |
| Sell at 50¢ | 371 | 0% | -$7,794.50 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5528 | 22 | 11% | 4% | -62% | -81% | -83% |
| 2–5 min | 31180 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22935 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35207 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6239 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6237 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6231 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6218 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6218 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6213 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6185 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6175 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6170 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3254 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3187 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3123 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2849 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2795 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2771 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2709 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2702 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2691 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2604 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2321 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2179 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1869 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 542 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47931 | 195 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46934 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7481 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8451 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13570 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18256 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8066 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23651 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,643 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 12:14:26 AM | PLATINUM | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:12:59 AM | BNB | UP | 2.0 min | -0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:12:59 AM | BTC | UP | 2.0 min | -0.172% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:12:59 AM | DOGE | UP | 2.0 min | -0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:12:59 AM | ETH | UP | 2.0 min | -0.176% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:12:43 AM | SOL | UP | 2.3 min | -0.227% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:12:43 AM | XRP | UP | 2.3 min | -0.274% | 0¢ | ❌ Lost | $0.00 |
| 12/29 12:12:27 AM | EURUSD | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:12:27 AM | GOLD | DOWN | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:34 AM | BRENT | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:34 AM | NATGAS | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:34 AM | NEAR | UP | 3.4 min | -0.532% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:34 AM | PALLADIUM | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:11:34 AM | WTI | DOWN | 3.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:10:38 AM | GBPUSD | DOWN | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:10:38 AM | USDMXN | UP | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:10:06 AM | COPPER | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:09:17 AM | HYPE | UP | 5.7 min | -0.373% | 6¢ | ❌ Lost | -$0.15 |
| 12/29 12:09:01 AM | ZEC | UP | 6.0 min | -0.740% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 12:07:51 AM | AUDUSD | DOWN | 7.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 12:07:19 AM | SILVER | DOWN | 7.7 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/29 12:06:09 AM | USDCAD | UP | 8.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | AUDUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | GBPUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | SILVER | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | XRP | UP | 16 sec | -0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:28 PM | BNB | UP | 32 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:28 PM | SOL | UP | 32 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:28 PM | ZEC | UP | 32 sec | -0.071% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:12 PM | BTC | UP | 48 sec | -0.114% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
