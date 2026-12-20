# 15-Minute 1¢ Study

*Updated Sun Dec 20, 2:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6006 finished bets | 1% | $205.40 | +32% | +3.42¢ | $82.35 / $123.05 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5720 | $123.20 | +20% |
| Volatility model ≥ 2%, hold to the close | 11295 | -$21.70 | -2% |
| Momentum model ≥ 2%, hold to the close | 9395 | -$38.65 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85001 | 84920 | 319 (0%) | 1.07% | -$5,777.05 (-56%) | Hold to the close: -$5,777.05 (-56%) |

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
| Volatility model | 49685 | 4.5% | 0.4% (203) | -645% | ❌ Worse |
| Momentum model | 49685 | 4.4% | 0.4% (203) | -668% | ❌ Worse |
| Mean-reversion model | 49685 | 7.9% | 0.4% (203) | -789% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49685 | 203 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11295 | 94 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6006 | 61 | +32% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3480 | 38 | +63% | -64% | -63% | -60% |
| Momentum model ≥ 2% | 9395 | 73 | -4% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5720 | 52 | +20% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3736 | 34 | +32% | -67% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20456 | 133 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14253 | 109 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9411 | 79 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49941 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84920 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 319 | 0% | -$5,777.05 | -56% | — |
| Sell at 2¢ | 3586 | 4% | -$8,932.69 | -87% | 47 sec |
| Sell at 3¢ | 2405 | 3% | -$8,927.10 | -87% | 49 sec |
| Sell at 5¢ | 1612 | 2% | -$8,789.25 | -86% | 63 sec |
| Sell at 10¢ | 966 | 1% | -$8,473.59 | -83% | 65 sec |
| Sell at 25¢ | 525 | 1% | -$7,819.30 | -76% | 80 sec |
| Sell at 50¢ | 333 | 0% | -$7,057.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4786 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27750 | 144 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20734 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31636 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5578 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5577 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5563 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5560 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5560 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5552 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5526 | 20 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5517 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5508 | 21 | 5% | 2% | -49% | -86% | -87% |
| WTI | 2922 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2916 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2858 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2596 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2550 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2522 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2456 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2444 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2435 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2362 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2053 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1935 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1556 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 365 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42957 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41963 | 145 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6776 | 26 | 2% | 1% | -27% | -81% | -80% |
| 0.05–0.1% | 7565 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12053 | 42 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16136 | 74 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7352 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21210 | 63 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19719 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20551 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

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
| 12/20 1:59:56 AM | SOL | DOWN | 4 sec | +0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:59:56 AM | ETH | DOWN | 4 sec | +0.035% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:59:38 AM | BTC | DOWN | 21 sec | +0.036% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:59:38 AM | ZEC | DOWN | 21 sec | +0.010% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:59:04 AM | HYPE | UP | 56 sec | -0.144% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 1:59:04 AM | NEAR | UP | 56 sec | -0.126% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:58:48 AM | XRP | DOWN | 72 sec | +0.051% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:56:58 AM | BNB | DOWN | 3.0 min | -0.051% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:54:52 AM | DOGE | DOWN | 5.1 min | +0.316% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:44:23 AM | BNB | DOWN | 36 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:44:23 AM | BTC | UP | 36 sec | -0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:44:23 AM | HYPE | UP | 36 sec | -0.085% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 1:44:07 AM | DOGE | UP | 52 sec | -0.116% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:44:07 AM | ETH | DOWN | 52 sec | +0.070% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 1:43:00 AM | XRP | UP | 2.0 min | -0.128% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:42:28 AM | NEAR | UP | 2.5 min | -0.379% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 1:29:48 AM | DOGE | UP | 11 sec | -0.020% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:29:30 AM | ZEC | DOWN | 30 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:29:30 AM | NEAR | DOWN | 30 sec | +0.171% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:28:58 AM | HYPE | DOWN | 62 sec | +0.065% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:23:39 AM | XRP | UP | 6.3 min | -0.319% | 4¢ | ❌ Lost | -$0.15 |
| 12/20 1:23:39 AM | BNB | UP | 6.3 min | -0.319% | 2¢ | ❌ Lost | -$0.15 |
| 12/20 1:23:39 AM | BTC | UP | 6.3 min | -0.306% | 4¢ | ❌ Lost | -$0.15 |
| 12/20 1:22:47 AM | ETH | UP | 7.2 min | -0.312% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:22:15 AM | SOL | UP | 7.8 min | -0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:14:43 AM | XRP | DOWN | 17 sec | -0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:14:27 AM | BNB | DOWN | 33 sec | -0.049% | 0¢ | ❌ Lost | $0.00 |
| 12/20 1:13:56 AM | ETH | DOWN | 63 sec | +0.091% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 1:13:20 AM | SOL | DOWN | 1.7 min | +0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:13:20 AM | NEAR | DOWN | 1.7 min | +0.327% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
