# 15-Minute 1¢ Study

*Updated Mon Dec 21, 10:02 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6157 finished bets | 1% | $189.05 | +28% | +3.07¢ | $88.70 / $100.35 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5856 | $108.95 | +18% |
| Volatility model ≥ 2%, hold to the close | 11566 | -$25.35 | -2% |
| Momentum model ≥ 2%, hold to the close | 9607 | -$61.60 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86848 | 86767 | 329 (0%) | 1.07% | -$5,854.55 (-56%) | Hold to the close: -$5,854.55 (-56%) |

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
| Volatility model | 50751 | 4.5% | 0.4% (211) | -638% | ❌ Worse |
| Momentum model | 50751 | 4.4% | 0.4% (211) | -663% | ❌ Worse |
| Mean-reversion model | 50751 | 7.9% | 0.4% (211) | -779% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50751 | 211 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11566 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6157 | 61 | +28% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3570 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9607 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5856 | 52 | +18% | -74% | -75% | -71% |
| Momentum model ≥ 10% | 3811 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20940 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14588 | 112 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9637 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51008 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20517 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15242 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86767 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,854.55 | -56% | — |
| Sell at 2¢ | 3680 | 4% | -$9,125.75 | -87% | 47 sec |
| Sell at 3¢ | 2463 | 3% | -$9,121.98 | -87% | 49 sec |
| Sell at 5¢ | 1649 | 2% | -$8,982.70 | -86% | 63 sec |
| Sell at 10¢ | 990 | 1% | -$8,645.65 | -83% | 65 sec |
| Sell at 25¢ | 541 | 1% | -$7,969.84 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,179.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4928 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28367 | 147 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21133 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32325 | 85 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5700 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5694 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5681 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5678 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5677 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5673 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5643 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5634 | 30 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 5628 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2980 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2971 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2902 | 11 | 5% | 2% | -54% | -84% | -85% |
| PLATINUM | 2649 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2599 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2566 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2508 | 7 | 2% | 1% | -74% | -82% | -81% |
| USDJPY | 2498 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2482 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2414 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2105 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1985 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1611 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 731 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 725 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 705 | 3 | 3% | 2% | -60% | -95% | -96% |
| 2YRRATE | 651 | 4 | 3% | 1% | -43% | -66% | -65% |
| USDMXN | 396 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 281 | 1 | 3% | 1% | -67% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43916 | 180 | 4% | 2% | -52% | -88% | -87% |
| DOWN (bought NO) | 42851 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6889 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7721 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12315 | 44 | 4% | 2% | -51% | -89% | -89% |
| 0.2–0.5% | 16536 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7487 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20198 | 96 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,370 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 9:59:49 AM | WTI | UP | 11 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:59:49 AM | BNB | DOWN | 11 sec | +0.007% | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:59:49 AM | SOL | DOWN | 11 sec | +0.015% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:49 AM | BTC | DOWN | 11 sec | +0.032% | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:59:49 AM | GOLD | DOWN | 11 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:59:31 AM | GBPUSD | DOWN | 29 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:31 AM | EURUSD | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:31 AM | NATGAS | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:15 AM | NEAR | DOWN | 45 sec | +0.300% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:15 AM | ETH | DOWN | 45 sec | +0.195% | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:59:15 AM | PALLADIUM | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:15 AM | USDJPY | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:59:15 AM | 2YRRATE | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:58:24 AM | USDCAD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:58:08 AM | BNB | UP | 1.9 min | -0.334% | 100¢ | ✅ Won | $13.85 |
| 12/21 9:58:08 AM | SOL | UP | 1.9 min | -0.193% | 99¢ | ✅ Won | $13.85 |
| 12/21 9:58:08 AM | ZEC | UP | 1.9 min | -0.444% | 0¢ | ❌ Lost | $0.00 |
| 12/21 9:58:08 AM | COPPER | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:57:34 AM | BTC | UP | 2.4 min | -0.522% | 100¢ | ✅ Won | $13.85 |
| 12/21 9:56:43 AM | 30YRRATE | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:56:43 AM | 10YRRATE | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:56:43 AM | 5YRRATE | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:55:26 AM | USDMXN | DOWN | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 9:52:36 AM | DOGE | DOWN | 7.4 min | +0.660% | 75¢ | ❌ Lost | -$0.15 |
| 12/21 9:52:36 AM | HYPE | DOWN | 7.4 min | +0.753% | 45¢ | ❌ Lost | -$0.15 |
| 12/21 9:52:04 AM | XRP | DOWN | 7.9 min | +0.573% | 7¢ | ❌ Lost | -$0.15 |
| 12/21 9:44:57 AM | 30YRRATE | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:44:57 AM | PLATINUM | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:44:57 AM | 5YRRATE | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 9:44:57 AM | AUDUSD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
