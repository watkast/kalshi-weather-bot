# 15-Minute 1¢ Study

*Updated Mon Dec 28, 8:49 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6719 finished bets | 1% | $140.95 | +19% | +2.10¢ | $115.00 / $25.95 |

*Expect about **73 buys a day** (~$10.97/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6346 | $72.25 | +11% |
| Momentum model ≥ 2%, hold to the close | 10420 | -$112.00 | -10% |
| Volatility model ≥ 2%, hold to the close | 12645 | -$112.50 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94686 | 94597 | 354 (0%) | 1.07% | -$6,430.50 (-56%) | Hold to the close: -$6,430.50 (-56%) |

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
| Volatility model | 55509 | 4.5% | 0.4% (225) | -640% | ❌ Worse |
| Momentum model | 55509 | 4.4% | 0.4% (225) | -664% | ❌ Worse |
| Mean-reversion model | 55509 | 7.9% | 0.4% (225) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55509 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12645 | 99 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6719 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3887 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10420 | 76 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6346 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4125 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22947 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16018 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10571 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55768 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22208 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16621 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94597 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,430.50 | -56% | — |
| Sell at 2¢ | 4083 | 4% | -$9,876.92 | -87% | 47 sec |
| Sell at 3¢ | 2742 | 3% | -$9,869.12 | -87% | 49 sec |
| Sell at 5¢ | 1815 | 2% | -$9,730.75 | -85% | 63 sec |
| Sell at 10¢ | 1072 | 1% | -$9,380.18 | -82% | 66 sec |
| Sell at 25¢ | 582 | 1% | -$8,648.08 | -76% | 80 sec |
| Sell at 50¢ | 370 | 0% | -$7,797.00 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5507 | 22 | 11% | 4% | -62% | -81% | -83% |
| 2–5 min | 31091 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22879 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35105 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6225 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6224 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6216 | 27 | 7% | 3% | -45% | -82% | -82% |
| SOL | 6205 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6205 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6201 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6172 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6163 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6157 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3243 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3178 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3111 | 12 | 6% | 3% | -53% | -83% | -84% |
| PLATINUM | 2835 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2785 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2759 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2698 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2692 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2682 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2592 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2309 | 11 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2167 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1859 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 536 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47777 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46820 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7458 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8430 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13537 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18223 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8058 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25928 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,649 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 8:44:48 PM | COPPER | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:44:48 PM | USDJPY | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:44:48 PM | WTI | UP | 11 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:44:29 PM | USDCAD | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:44:29 PM | USDMXN | UP | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:43:57 PM | GOLD | DOWN | 62 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 8:43:41 PM | AUDUSD | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:43:41 PM | PALLADIUM | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:43:41 PM | PLATINUM | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:42:15 PM | NEAR | DOWN | 2.8 min | +0.600% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:42:15 PM | SILVER | DOWN | 2.8 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/28 8:42:15 PM | XRP | DOWN | 2.8 min | +0.208% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:42:15 PM | ZEC | DOWN | 2.8 min | +0.409% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:41:43 PM | BNB | DOWN | 3.3 min | +0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:41:43 PM | HYPE | DOWN | 3.3 min | +0.252% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:41:08 PM | ETH | DOWN | 3.9 min | +0.258% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:41:08 PM | SOL | DOWN | 3.9 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:40:52 PM | BTC | DOWN | 4.1 min | +0.255% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:40:36 PM | DOGE | DOWN | 4.4 min | +0.362% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:39:47 PM | NATGAS | UP | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:29:50 PM | DOGE | UP | 9 sec | -0.008% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:29:50 PM | USDJPY | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:29:34 PM | HYPE | DOWN | 25 sec | +0.062% | 0¢ | ❌ Lost | $0.00 |
| 12/28 8:29:34 PM | SILVER | UP | 25 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:29:34 PM | SOL | DOWN | 25 sec | +0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/28 8:29:18 PM | BTC | DOWN | 42 sec | +0.131% | 0¢ | ❌ Lost | $0.00 |
| 12/28 8:29:18 PM | ETH | DOWN | 42 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/28 8:29:18 PM | NATGAS | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:29:18 PM | NEAR | DOWN | 42 sec | +0.274% | 0¢ | ❌ Lost | $0.00 |
| 12/28 8:28:33 PM | GBPUSD | UP | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
