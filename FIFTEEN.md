# 15-Minute 1¢ Study

*Updated Thu Dec 24, 4:19 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6319 finished bets | 1% | $185.80 | +27% | +2.94¢ | $80.75 / $105.05 |

*Expect about **72 buys a day** (~$10.87/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5999 | $108.55 | +17% |
| Volatility model ≥ 2%, hold to the close | 11880 | -$34.25 | -2% |
| Momentum model ≥ 2%, hold to the close | 9859 | -$75.95 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90192 | 90103 | 340 (0%) | 1.07% | -$6,109.75 (-56%) | Hold to the close: -$6,109.75 (-56%) |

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
| Volatility model | 52264 | 4.5% | 0.4% (217) | -635% | ❌ Worse |
| Momentum model | 52264 | 4.4% | 0.4% (217) | -660% | ❌ Worse |
| Mean-reversion model | 52264 | 7.9% | 0.4% (217) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52264 | 217 | -45% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11880 | 98 | -2% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6319 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3657 | 39 | +60% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9859 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5999 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3899 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21570 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15032 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9928 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52521 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21475 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16107 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90103 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,109.75 | -56% | — |
| Sell at 2¢ | 3836 | 4% | -$9,466.39 | -87% | 47 sec |
| Sell at 3¢ | 2566 | 3% | -$9,463.01 | -87% | 49 sec |
| Sell at 5¢ | 1704 | 2% | -$9,328.15 | -86% | 63 sec |
| Sell at 10¢ | 1017 | 1% | -$8,977.48 | -83% | 65 sec |
| Sell at 25¢ | 553 | 1% | -$8,283.32 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,471.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5148 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29468 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21923 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33549 | 88 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5869 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5863 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5854 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5847 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5842 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5841 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5807 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5804 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5794 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3104 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3101 | 11 | 4% | 1% | -55% | -78% | -80% |
| SILVER | 3036 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2767 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2714 | 11 | 3% | 1% | -62% | -92% | -91% |
| GBPUSD | 2679 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2619 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2613 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2590 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2525 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2230 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2094 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1733 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 786 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 765 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 747 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 682 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 472 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45533 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44570 | 155 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7025 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7898 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12694 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17067 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7777 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22605 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24703 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,339 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 4:14:46 AM | BNB | DOWN | 13 sec | -0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:14:46 AM | NEAR | DOWN | 13 sec | +0.097% | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:14:46 AM | XRP | DOWN | 13 sec | -0.013% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:25 AM | BRENT | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:25 AM | EURUSD | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:25 AM | ZEC | UP | 35 sec | -0.133% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:14:09 AM | NATGAS | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:13:53 AM | GOLD | DOWN | 67 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:13:53 AM | WTI | DOWN | 67 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/24 4:13:22 AM | DOGE | UP | 1.6 min | -0.186% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:13:06 AM | 30YRRATE | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:13:06 AM | 5YRRATE | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:12:33 AM | 2YRRATE | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:12:33 AM | HYPE | UP | 2.4 min | -0.263% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:12:33 AM | SOL | DOWN | 2.4 min | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 4:11:54 AM | USDJPY | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:11:23 AM | SILVER | UP | 3.6 min | — | 12¢ | ❌ Lost | -$0.15 |
| 12/24 4:11:05 AM | 10YRRATE | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 4:10:49 AM | ETH | UP | 4.2 min | -0.306% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:59:45 AM | NATGAS | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:59:45 AM | SOL | UP | 15 sec | -0.071% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:58:56 AM | USDMXN | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:58:40 AM | BRENT | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 3:58:40 AM | BTC | UP | 80 sec | -0.171% | 0¢ | ❌ Lost | $0.00 |
| 12/24 3:58:40 AM | NEAR | UP | 80 sec | -0.348% | 4¢ | ❌ Lost | -$0.15 |
| 12/24 3:58:40 AM | WTI | UP | 80 sec | — | 1¢ | ❌ Lost | $0.00 |
| 12/24 3:57:41 AM | ETH | UP | 2.3 min | -0.205% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:56:53 AM | BNB | UP | 3.1 min | -0.229% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:56:37 AM | DOGE | UP | 3.4 min | -0.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 3:56:37 AM | ZEC | UP | 3.4 min | -0.654% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
