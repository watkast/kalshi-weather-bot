# 15-Minute 1¢ Study

*Updated Tue Dec 22, 4:46 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6197 finished bets | 1% | $185.00 | +28% | +2.99¢ | $86.45 / $98.55 |

*Expect about **73 buys a day** (~$10.91/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5886 | $105.80 | +17% |
| Volatility model ≥ 2%, hold to the close | 11633 | -$32.70 | -2% |
| Momentum model ≥ 2%, hold to the close | 9665 | -$67.90 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87622 | 87533 | 329 (0%) | 1.07% | -$5,948.75 (-56%) | Hold to the close: -$5,948.75 (-56%) |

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
| Volatility model | 51076 | 4.5% | 0.4% (211) | -639% | ❌ Worse |
| Momentum model | 51076 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 51076 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51076 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11633 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6197 | 61 | +28% | -73% | -71% | -68% |
| Volatility model ≥ 10% | 3585 | 38 | +58% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9665 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5886 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3827 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21076 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14681 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9694 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51333 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20740 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15460 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87533 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,948.75 | -56% | — |
| Sell at 2¢ | 3706 | 4% | -$9,213.19 | -87% | 47 sec |
| Sell at 3¢ | 2480 | 3% | -$9,209.55 | -87% | 49 sec |
| Sell at 5¢ | 1657 | 2% | -$9,071.70 | -86% | 63 sec |
| Sell at 10¢ | 992 | 1% | -$8,737.23 | -83% | 66 sec |
| Sell at 25¢ | 541 | 1% | -$8,064.04 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,273.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4981 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28616 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21328 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32594 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5737 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5730 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5717 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5715 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5713 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5709 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5678 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5670 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5664 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3010 | 11 | 4% | 1% | -54% | -78% | -79% |
| GOLD | 3004 | 10 | 6% | 2% | -59% | -82% | -83% |
| SILVER | 2932 | 11 | 5% | 2% | -55% | -84% | -85% |
| PLATINUM | 2675 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2629 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2596 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2532 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2526 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2508 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2439 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2136 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2016 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1640 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 745 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 734 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 714 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 656 | 4 | 3% | 1% | -43% | -66% | -66% |
| USDMXN | 416 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 292 | 1 | 3% | 1% | -68% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44290 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43243 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6913 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7776 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12416 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16649 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7519 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22225 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20377 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21001 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,356 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 4:44:50 AM | WTI | DOWN | 10 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:44:50 AM | ETH | UP | 10 sec | -0.073% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:44:50 AM | USDMXN | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:44:30 AM | HYPE | DOWN | 30 sec | +0.100% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:44:30 AM | GBPUSD | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:44:14 AM | ZEC | DOWN | 46 sec | +0.188% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:44:14 AM | XRP | UP | 46 sec | -0.080% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:44:14 AM | NEAR | UP | 46 sec | -0.150% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:44:14 AM | DOGE | UP | 46 sec | -0.067% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:44:14 AM | SOL | UP | 46 sec | -0.152% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:43:58 AM | BTC | UP | 62 sec | -0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:43:58 AM | BNB | UP | 62 sec | -0.106% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:43:43 AM | USDCAD | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:42:19 AM | SILVER | UP | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:42:19 AM | COPPER | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:42:19 AM | 30YRRATE | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:42:03 AM | 5YRRATE | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:42:03 AM | GOLD | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:41:47 AM | 10YRRATE | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:55 AM | PALLADIUM | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:55 AM | SILVER | UP | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:29:55 AM | USDMXN | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:55 AM | PLATINUM | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:35 AM | 10YRRATE | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:19 AM | EURUSD | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:19 AM | BTC | UP | 41 sec | -0.117% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:29:19 AM | ETH | UP | 41 sec | -0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:29:19 AM | USDCAD | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:19 AM | GBPUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:03 AM | DOGE | UP | 57 sec | -0.100% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
