# 15-Minute 1¢ Study

*Updated Mon Dec 21, 10:34 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6161 finished bets | 1% | $188.60 | +28% | +3.06¢ | $88.40 / $100.20 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5858 | $108.80 | +18% |
| Volatility model ≥ 2%, hold to the close | 11571 | -$25.80 | -2% |
| Momentum model ≥ 2%, hold to the close | 9610 | -$61.90 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86887 | 86806 | 329 (0%) | 1.07% | -$5,859.20 (-56%) | Hold to the close: -$5,859.20 (-56%) |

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
| Volatility model | 50768 | 4.5% | 0.4% (211) | -639% | ❌ Worse |
| Momentum model | 50768 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 50768 | 7.9% | 0.4% (211) | -779% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50768 | 211 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11571 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6161 | 61 | +28% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3571 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9610 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5858 | 52 | +18% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3813 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20947 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14595 | 112 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9641 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51025 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20530 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15251 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86806 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,859.20 | -56% | — |
| Sell at 2¢ | 3682 | 4% | -$9,129.88 | -87% | 47 sec |
| Sell at 3¢ | 2465 | 3% | -$9,125.85 | -87% | 49 sec |
| Sell at 5¢ | 1650 | 2% | -$8,986.70 | -86% | 63 sec |
| Sell at 10¢ | 990 | 1% | -$8,650.30 | -83% | 65 sec |
| Sell at 25¢ | 541 | 1% | -$7,974.49 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,183.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4928 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28382 | 147 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21143 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32339 | 85 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5702 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5696 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5683 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5680 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5678 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5675 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5645 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5636 | 30 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 5630 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2982 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2973 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2904 | 11 | 5% | 2% | -54% | -84% | -85% |
| PLATINUM | 2651 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2599 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2568 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2509 | 7 | 2% | 1% | -74% | -82% | -81% |
| USDJPY | 2498 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2483 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2415 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2107 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1987 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1613 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 731 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 725 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 705 | 3 | 3% | 2% | -60% | -95% | -96% |
| 2YRRATE | 651 | 4 | 3% | 1% | -43% | -66% | -65% |
| USDMXN | 397 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 283 | 1 | 3% | 1% | -67% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43942 | 180 | 4% | 2% | -52% | -88% | -87% |
| DOWN (bought NO) | 42864 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6892 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7724 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12316 | 44 | 4% | 2% | -51% | -89% | -89% |
| 0.2–0.5% | 16546 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7487 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20237 | 96 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,369 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 10:29:56 AM | BNB | DOWN | 4 sec | -0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:29:56 AM | SILVER | UP | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:29:41 AM | NATGAS | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:41 AM | BRENT | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:41 AM | SOL | UP | 18 sec | -0.016% | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:29:41 AM | ETH | DOWN | 18 sec | +0.045% | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:29:23 AM | NEAR | DOWN | 36 sec | +0.054% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:23 AM | PLATINUM | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:23 AM | AUDUSD | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:23 AM | USDCAD | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:23 AM | GOLD | UP | 36 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 10:29:07 AM | XRP | DOWN | 52 sec | +0.053% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 10:28:35 AM | WTI | DOWN | 85 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 10:28:35 AM | HYPE | UP | 85 sec | -0.245% | 4¢ | ❌ Lost | -$0.15 |
| 12/21 10:28:35 AM | BTC | UP | 85 sec | -0.136% | 5¢ | ❌ Lost | -$0.15 |
| 12/21 10:28:35 AM | ZEC | DOWN | 85 sec | +0.388% | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:27:59 AM | INX | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:27:26 AM | GBPUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:27:26 AM | PALLADIUM | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:14:39 AM | NEAR | DOWN | 21 sec | +0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:14:07 AM | USDCAD | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:13:52 AM | PLATINUM | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:13:35 AM | BTC | UP | 85 sec | -0.319% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 10:13:35 AM | ZEC | UP | 85 sec | -0.381% | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:13:19 AM | GBPUSD | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:13:19 AM | WTI | UP | 1.7 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 10:13:19 AM | BRENT | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:12:44 AM | INX | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 10:12:24 AM | DOGE | UP | 2.6 min | -0.362% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 10:12:24 AM | HYPE | UP | 2.6 min | -0.447% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
