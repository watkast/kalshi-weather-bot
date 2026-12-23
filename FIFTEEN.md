# 15-Minute 1¢ Study

*Updated Tue Dec 22, 7:07 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6228 finished bets | 1% | $181.40 | +27% | +2.91¢ | $84.65 / $96.75 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5915 | $103.10 | +16% |
| Volatility model ≥ 2%, hold to the close | 11700 | -$40.80 | -3% |
| Momentum model ≥ 2%, hold to the close | 9719 | -$73.90 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88393 | 88302 | 335 (0%) | 1.07% | -$5,961.20 (-56%) | Hold to the close: -$5,961.20 (-56%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 51431 | 4.5% | 0.4% (215) | -632% | ❌ Worse |
| Momentum model | 51431 | 4.4% | 0.4% (215) | -657% | ❌ Worse |
| Mean-reversion model | 51431 | 7.9% | 0.4% (215) | -772% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51431 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11700 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6228 | 61 | +27% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3602 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9719 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5915 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3844 | 34 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21238 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14795 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9768 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51688 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20952 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15662 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88302 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 335 | 0% | -$5,961.20 | -56% | — |
| Sell at 2¢ | 3761 | 4% | -$9,295.34 | -87% | 47 sec |
| Sell at 3¢ | 2518 | 3% | -$9,291.18 | -87% | 49 sec |
| Sell at 5¢ | 1678 | 2% | -$9,154.50 | -86% | 63 sec |
| Sell at 10¢ | 1007 | 1% | -$8,814.03 | -83% | 66 sec |
| Sell at 25¢ | 549 | 1% | -$8,120.01 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,315.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5025 | 21 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 28913 | 149 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21484 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32866 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5778 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5767 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5759 | 26 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5754 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5753 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5750 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5714 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5710 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5703 | 22 | 5% | 2% | -49% | -86% | -87% |
| WTI | 3036 | 11 | 4% | 2% | -55% | -78% | -79% |
| GOLD | 3034 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2964 | 12 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2702 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2653 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2619 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2556 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2549 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2530 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2465 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2162 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2040 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1665 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 426 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44672 | 182 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43630 | 153 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6937 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7797 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12470 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16764 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7660 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 23995 | 67 | 4% | 2% | -68% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,359 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 7:06:09 PM | ETH | UP | 8.8 min | -1.399% | — | In play | — |
| 12/22 7:06:09 PM | BNB | UP | 8.8 min | -1.001% | — | In play | — |
| 12/22 6:59:50 PM | GBPUSD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:50 PM | BTC | UP | 9 sec | -0.049% | 0¢ | ❌ Lost | $0.00 |
| 12/22 6:59:50 PM | NEAR | DOWN | 9 sec | -0.005% | 0¢ | ❌ Lost | $0.00 |
| 12/22 6:59:34 PM | XRP | DOWN | 25 sec | +0.052% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:18 PM | HYPE | DOWN | 41 sec | +0.173% | 0¢ | ❌ Lost | $0.00 |
| 12/22 6:59:18 PM | AUDUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:18 PM | BNB | DOWN | 41 sec | -0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:18 PM | PLATINUM | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:18 PM | ZEC | DOWN | 41 sec | +0.496% | 0¢ | ❌ Lost | $0.00 |
| 12/22 6:59:02 PM | WTI | UP | 58 sec | — | 4¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:02 PM | ETH | DOWN | 58 sec | +0.185% | 0¢ | ❌ Lost | $0.00 |
| 12/22 6:59:02 PM | DOGE | DOWN | 58 sec | +0.185% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:59:02 PM | NATGAS | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:58:40 PM | GOLD | DOWN | 80 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:58:40 PM | PALLADIUM | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:57:53 PM | BRENT | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:57:53 PM | USDMXN | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:56:06 PM | SILVER | DOWN | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:56:06 PM | COPPER | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:44:41 PM | WTI | DOWN | 18 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:44:25 PM | SILVER | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:44:25 PM | USDCAD | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:44:25 PM | NEAR | UP | 34 sec | -0.206% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:44:09 PM | ETH | UP | 50 sec | -0.150% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:44:09 PM | COPPER | UP | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:43:00 PM | NATGAS | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 6:42:44 PM | SOL | UP | 2.3 min | -0.367% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 6:42:44 PM | ZEC | UP | 2.3 min | -1.178% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
