# 15-Minute 1¢ Study

*Updated Mon Dec 21, 7:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6149 finished bets | 1% | $189.80 | +29% | +3.09¢ | $89.15 / $100.65 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5849 | $109.55 | +18% |
| Volatility model ≥ 2%, hold to the close | 11547 | -$37.10 | -3% |
| Momentum model ≥ 2%, hold to the close | 9594 | -$60.40 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 86653 | 86572 | 325 (0%) | 1.07% | -$5,886.70 (-56%) | Hold to the close: -$5,886.70 (-56%) |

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
| Volatility model | 50676 | 4.5% | 0.4% (208) | -643% | ❌ Worse |
| Momentum model | 50676 | 4.4% | 0.4% (208) | -668% | ❌ Worse |
| Mean-reversion model | 50676 | 7.9% | 0.4% (208) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50676 | 208 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11547 | 95 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6149 | 61 | +29% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3568 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9594 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5849 | 52 | +18% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3807 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20901 | 135 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14563 | 111 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9623 | 81 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50933 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20465 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15174 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 86572 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 325 | 0% | -$5,886.70 | -56% | — |
| Sell at 2¢ | 3666 | 4% | -$9,105.54 | -87% | 47 sec |
| Sell at 3¢ | 2450 | 3% | -$9,103.20 | -87% | 49 sec |
| Sell at 5¢ | 1639 | 2% | -$8,965.35 | -86% | 63 sec |
| Sell at 10¢ | 982 | 1% | -$8,646.28 | -83% | 65 sec |
| Sell at 25¢ | 534 | 1% | -$7,983.16 | -76% | 80 sec |
| Sell at 50¢ | 339 | 0% | -$7,196.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4920 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28303 | 146 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 21089 | 75 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 32246 | 84 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5691 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5687 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5673 | 25 | 7% | 3% | -44% | -82% | -82% |
| DOGE | 5670 | 18 | 5% | 2% | -59% | -86% | -86% |
| SOL | 5669 | 22 | 5% | 2% | -49% | -86% | -87% |
| BNB | 5664 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5635 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5625 | 29 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 5619 | 22 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2972 | 11 | 4% | 1% | -54% | -78% | -79% |
| GOLD | 2963 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2898 | 11 | 5% | 2% | -54% | -84% | -85% |
| PLATINUM | 2641 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2593 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2559 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2502 | 7 | 2% | 1% | -74% | -82% | -81% |
| USDJPY | 2491 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2477 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2407 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2099 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1979 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1605 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 724 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 720 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 698 | 3 | 3% | 2% | -60% | -95% | -96% |
| 2YRRATE | 647 | 4 | 3% | 1% | -42% | -66% | -65% |
| USDMXN | 389 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43811 | 177 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 42761 | 148 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6883 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7711 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12303 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16501 | 78 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7475 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20003 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20821 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,382 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 6:59:56 AM | COPPER | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:59:56 AM | BRENT | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:59:56 AM | XRP | DOWN | 4 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:59:56 AM | USDJPY | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:59:20 AM | ZEC | DOWN | 39 sec | +0.163% | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:59:04 AM | HYPE | DOWN | 55 sec | +0.061% | 3¢ | ❌ Lost | -$0.15 |
| 12/21 6:58:31 AM | BNB | DOWN | 89 sec | +0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:58:31 AM | BTC | DOWN | 89 sec | +0.106% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:58:31 AM | NEAR | DOWN | 89 sec | +0.372% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:58:12 AM | ETH | DOWN | 1.8 min | +0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:57:56 AM | SOL | DOWN | 2.1 min | +0.194% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:57:56 AM | DOGE | DOWN | 2.1 min | +0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:57:40 AM | USDMXN | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:57:05 AM | SILVER | UP | 2.9 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/21 6:57:05 AM | PALLADIUM | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:56:49 AM | GOLD | UP | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:56:33 AM | NATGAS | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:56:17 AM | AUDUSD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:55:18 AM | GBPUSD | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:53:58 AM | USDCAD | UP | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:53:08 AM | EURUSD | DOWN | 6.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:47 AM | 30YRRATE | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:47 AM | ETH | UP | 12 sec | -0.030% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:47 AM | AUDUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:47 AM | BRENT | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:47 AM | ZEC | UP | 12 sec | -0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:44:31 AM | XRP | UP | 29 sec | -0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/21 6:44:31 AM | 5YRRATE | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:31 AM | EURUSD | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 6:44:14 AM | SOL | UP | 45 sec | -0.149% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
