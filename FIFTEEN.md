# 15-Minute 1¢ Study

*Updated Sun Dec 20, 1:35 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6003 finished bets | 1% | $205.55 | +32% | +3.42¢ | $82.50 / $123.05 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5717 | $123.50 | +20% |
| Volatility model ≥ 2%, hold to the close | 11291 | -$21.40 | -2% |
| Momentum model ≥ 2%, hold to the close | 9392 | -$38.35 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84985 | 84904 | 319 (0%) | 1.07% | -$5,775.40 (-56%) | Hold to the close: -$5,775.40 (-56%) |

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
| Volatility model | 49669 | 4.5% | 0.4% (203) | -644% | ❌ Worse |
| Momentum model | 49669 | 4.4% | 0.4% (203) | -668% | ❌ Worse |
| Mean-reversion model | 49669 | 7.9% | 0.4% (203) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49669 | 203 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11291 | 94 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6003 | 61 | +32% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3477 | 38 | +63% | -64% | -63% | -60% |
| Momentum model ≥ 2% | 9392 | 73 | -4% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5717 | 52 | +20% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3734 | 34 | +33% | -67% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20450 | 133 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14249 | 109 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9407 | 79 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49925 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84904 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 319 | 0% | -$5,775.40 | -56% | — |
| Sell at 2¢ | 3586 | 4% | -$8,931.04 | -87% | 47 sec |
| Sell at 3¢ | 2405 | 3% | -$8,925.45 | -87% | 49 sec |
| Sell at 5¢ | 1612 | 2% | -$8,787.60 | -86% | 63 sec |
| Sell at 10¢ | 966 | 1% | -$8,471.94 | -83% | 65 sec |
| Sell at 25¢ | 525 | 1% | -$7,817.65 | -76% | 80 sec |
| Sell at 50¢ | 333 | 0% | -$7,055.65 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4785 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27748 | 144 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20732 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31625 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5577 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5575 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5562 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5558 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5558 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5550 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5524 | 20 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5515 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5506 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 42950 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41954 | 145 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6772 | 26 | 2% | 1% | -27% | -81% | -80% |
| 0.05–0.1% | 7559 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12049 | 42 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16134 | 74 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7352 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21194 | 63 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19719 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20551 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,354 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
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
| 12/20 1:13:04 AM | BTC | DOWN | 1.9 min | +0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:11:58 AM | ZEC | DOWN | 3.0 min | +0.250% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:11:22 AM | DOGE | DOWN | 3.6 min | +0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 1:10:15 AM | HYPE | DOWN | 4.7 min | +0.319% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:59:44 AM | NEAR | DOWN | 16 sec | +0.122% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:59:25 AM | DOGE | DOWN | 34 sec | +0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:59:25 AM | SOL | DOWN | 34 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:59:25 AM | BTC | DOWN | 34 sec | +0.046% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:59:09 AM | HYPE | DOWN | 50 sec | +0.005% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:57:07 AM | XRP | DOWN | 2.9 min | +0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:56:35 AM | ETH | DOWN | 3.4 min | +0.193% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:56:20 AM | BNB | DOWN | 3.6 min | +0.082% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:44:58 AM | NEAR | DOWN | 1 sec | +0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:44:58 AM | ZEC | UP | 1 sec | -0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:44:07 AM | BNB | DOWN | 52 sec | +0.047% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:42:08 AM | BTC | DOWN | 2.9 min | +0.209% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
