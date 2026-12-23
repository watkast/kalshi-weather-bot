# 15-Minute 1¢ Study

*Updated Wed Dec 23, 12:33 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6250 finished bets | 1% | $179.00 | +27% | +2.86¢ | $83.60 / $95.40 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5934 | $101.30 | +16% |
| Volatility model ≥ 2%, hold to the close | 11744 | -$46.35 | -3% |
| Momentum model ≥ 2%, hold to the close | 9752 | -$77.80 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88796 | 88707 | 337 (0%) | 1.07% | -$5,984.95 (-56%) | Hold to the close: -$5,984.95 (-56%) |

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
| Volatility model | 51620 | 4.5% | 0.4% (215) | -633% | ❌ Worse |
| Momentum model | 51620 | 4.4% | 0.4% (215) | -658% | ❌ Worse |
| Mean-reversion model | 51620 | 7.9% | 0.4% (215) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51620 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11744 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6250 | 61 | +27% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3612 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9752 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5934 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3856 | 34 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21320 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14853 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9808 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51877 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21084 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15746 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88707 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 337 | 0% | -$5,984.95 | -56% | — |
| Sell at 2¢ | 3778 | 4% | -$9,328.67 | -87% | 47 sec |
| Sell at 3¢ | 2528 | 3% | -$9,325.03 | -87% | 49 sec |
| Sell at 5¢ | 1686 | 2% | -$9,187.05 | -86% | 63 sec |
| Sell at 10¢ | 1010 | 1% | -$8,833.85 | -83% | 66 sec |
| Sell at 25¢ | 550 | 1% | -$8,140.45 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,339.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5048 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29067 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21585 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32993 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5799 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5788 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5780 | 26 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5776 | 24 | 5% | 2% | -45% | -87% | -87% |
| DOGE | 5774 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5771 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5734 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5731 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5724 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3054 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3051 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 2983 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2720 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2667 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2634 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2572 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2564 | 7 | 2% | 1% | -75% | -96% | -95% |
| NATGAS | 2541 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2481 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2178 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2052 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1682 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 438 | 1 | 1% | 0% | -79% | -78% | -78% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44887 | 183 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43820 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6952 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7812 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12509 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16846 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7698 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22283 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,363 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 12:29:52 AM | GBPUSD | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:29:21 AM | USDMXN | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:29:21 AM | EURUSD | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:28:40 AM | BRENT | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:28:40 AM | NATGAS | UP | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:28:24 AM | BTC | DOWN | 1.6 min | +0.152% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:28:09 AM | BNB | DOWN | 1.8 min | +0.058% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:27:35 AM | WTI | UP | 2.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:27:02 AM | ETH | DOWN | 3.0 min | +0.305% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:27:02 AM | ZEC | DOWN | 3.0 min | +0.517% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:27:02 AM | HYPE | DOWN | 3.0 min | +0.339% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:25:52 AM | COPPER | DOWN | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:25:52 AM | USDJPY | DOWN | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:24:57 AM | PLATINUM | DOWN | 5.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:24:40 AM | PALLADIUM | DOWN | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:24:40 AM | SOL | DOWN | 5.3 min | +0.534% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:23:46 AM | SILVER | DOWN | 6.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:23:31 AM | GOLD | DOWN | 6.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:22:27 AM | NEAR | DOWN | 7.5 min | +0.898% | 3¢ | ❌ Lost | -$0.15 |
| 12/23 12:22:27 AM | DOGE | DOWN | 7.5 min | +0.735% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:22:27 AM | XRP | DOWN | 7.5 min | +0.679% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:14:47 AM | ETH | UP | 13 sec | -0.035% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:14:47 AM | USDJPY | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:14:31 AM | NATGAS | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 12:14:31 AM | ZEC | UP | 29 sec | -0.129% | 0¢ | ❌ Lost | $0.00 |
| 12/23 12:14:31 AM | SOL | DOWN | 29 sec | +0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/23 12:14:15 AM | NEAR | UP | 45 sec | -0.075% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 12:14:15 AM | BTC | DOWN | 45 sec | +0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/23 12:14:15 AM | BNB | DOWN | 45 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/23 12:14:15 AM | AUDUSD | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
