# 15-Minute 1¢ Study

*Updated Sun Dec 20, 1:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6000 finished bets | 1% | $205.85 | +32% | +3.43¢ | $82.65 / $123.20 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5715 | $123.65 | +20% |
| Volatility model ≥ 2%, hold to the close | 11287 | -$20.95 | -2% |
| Momentum model ≥ 2%, hold to the close | 9389 | -$38.05 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84967 | 84886 | 319 (0%) | 1.07% | -$5,773.45 (-56%) | Hold to the close: -$5,773.45 (-56%) |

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
| Volatility model | 49651 | 4.5% | 0.4% (203) | -643% | ❌ Worse |
| Momentum model | 49651 | 4.4% | 0.4% (203) | -667% | ❌ Worse |
| Mean-reversion model | 49651 | 7.9% | 0.4% (203) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49651 | 203 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11287 | 94 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6000 | 61 | +32% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3474 | 38 | +63% | -64% | -63% | -60% |
| Momentum model ≥ 2% | 9389 | 73 | -4% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5715 | 52 | +20% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3732 | 34 | +33% | -67% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20437 | 133 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14240 | 109 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9398 | 79 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49907 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84886 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 319 | 0% | -$5,773.45 | -56% | — |
| Sell at 2¢ | 3584 | 4% | -$8,929.61 | -87% | 47 sec |
| Sell at 3¢ | 2403 | 3% | -$8,924.28 | -87% | 49 sec |
| Sell at 5¢ | 1612 | 2% | -$8,785.65 | -86% | 63 sec |
| Sell at 10¢ | 966 | 1% | -$8,469.99 | -83% | 65 sec |
| Sell at 25¢ | 525 | 1% | -$7,815.70 | -76% | 80 sec |
| Sell at 50¢ | 333 | 0% | -$7,053.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4780 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27745 | 144 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20727 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31620 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5575 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5573 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5560 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5556 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5556 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5548 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5522 | 20 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5513 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5504 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 42944 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41942 | 145 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6769 | 26 | 2% | 1% | -27% | -81% | -80% |
| 0.05–0.1% | 7556 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12045 | 42 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16126 | 74 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7352 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21176 | 63 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19719 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20551 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,350 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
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
| 12/20 12:42:08 AM | HYPE | DOWN | 2.9 min | +0.260% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:41:36 AM | XRP | DOWN | 3.4 min | +0.166% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:41:36 AM | DOGE | DOWN | 3.4 min | +0.284% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:41:20 AM | SOL | DOWN | 3.7 min | +0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:41:01 AM | ETH | DOWN | 4.0 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:29:10 AM | BNB | DOWN | 49 sec | -0.051% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:28:54 AM | DOGE | DOWN | 65 sec | -0.016% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 12:28:20 AM | NEAR | UP | 1.6 min | -0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:27:48 AM | SOL | DOWN | 2.2 min | +0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:26:25 AM | HYPE | UP | 3.6 min | -0.316% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:14:43 AM | NEAR | DOWN | 17 sec | +0.008% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:14:11 AM | DOGE | UP | 49 sec | -0.026% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:13:19 AM | SOL | UP | 1.7 min | -0.109% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:13:01 AM | XRP | UP | 2.0 min | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:12:24 AM | ZEC | UP | 2.6 min | -0.359% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:12:08 AM | BNB | UP | 2.9 min | -0.219% | 0¢ | ❌ Lost | $0.00 |
| 12/20 12:12:08 AM | BTC | UP | 2.9 min | -0.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 12:11:36 AM | ETH | UP | 3.4 min | -0.204% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
