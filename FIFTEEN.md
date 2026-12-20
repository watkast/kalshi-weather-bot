# 15-Minute 1¢ Study

*Updated Sun Dec 20, 3:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6010 finished bets | 1% | $204.80 | +32% | +3.41¢ | $82.20 / $122.60 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5725 | $122.45 | +20% |
| Volatility model ≥ 2%, hold to the close | 11305 | -$23.20 | -2% |
| Momentum model ≥ 2%, hold to the close | 9402 | -$39.70 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85037 | 84956 | 319 (0%) | 1.07% | -$5,781.70 (-56%) | Hold to the close: -$5,781.70 (-56%) |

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
| Volatility model | 49721 | 4.5% | 0.4% (203) | -645% | ❌ Worse |
| Momentum model | 49721 | 4.4% | 0.4% (203) | -668% | ❌ Worse |
| Mean-reversion model | 49721 | 7.9% | 0.4% (203) | -789% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49721 | 203 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11305 | 94 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6010 | 61 | +32% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3481 | 38 | +63% | -64% | -63% | -60% |
| Momentum model ≥ 2% | 9402 | 73 | -4% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5725 | 52 | +20% | -74% | -74% | -71% |
| Momentum model ≥ 10% | 3737 | 34 | +32% | -67% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20476 | 133 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14269 | 109 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9424 | 79 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49977 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84956 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 319 | 0% | -$5,781.70 | -56% | — |
| Sell at 2¢ | 3588 | 4% | -$8,936.82 | -87% | 47 sec |
| Sell at 3¢ | 2407 | 3% | -$8,930.97 | -87% | 49 sec |
| Sell at 5¢ | 1612 | 2% | -$8,793.90 | -86% | 63 sec |
| Sell at 10¢ | 966 | 1% | -$8,478.24 | -83% | 65 sec |
| Sell at 25¢ | 525 | 1% | -$7,823.95 | -76% | 80 sec |
| Sell at 50¢ | 333 | 0% | -$7,061.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4790 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27769 | 144 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 20742 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31641 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5582 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5581 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5567 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5564 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5564 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5556 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5530 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5521 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5512 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 42977 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41979 | 145 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6777 | 26 | 2% | 1% | -27% | -81% | -80% |
| 0.05–0.1% | 7567 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12065 | 42 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16156 | 74 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7353 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21246 | 63 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19719 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20551 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,360 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 2:59:11 AM | BNB | DOWN | 49 sec | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:58:35 AM | SOL | UP | 84 sec | -0.103% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:58:17 AM | BTC | UP | 1.7 min | -0.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:58:01 AM | NEAR | UP | 2.0 min | -0.218% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:57:45 AM | XRP | UP | 2.2 min | -0.166% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:57:29 AM | HYPE | UP | 2.5 min | -0.203% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:57:09 AM | ETH | UP | 2.9 min | -0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:57:09 AM | DOGE | UP | 2.9 min | -0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:53:13 AM | ZEC | UP | 6.8 min | -0.564% | 3¢ | ❌ Lost | -$0.15 |
| 12/20 2:44:04 AM | NEAR | DOWN | 56 sec | +0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:44:04 AM | ZEC | DOWN | 56 sec | +0.051% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 2:43:33 AM | BTC | DOWN | 87 sec | +0.123% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 2:43:33 AM | SOL | DOWN | 87 sec | +0.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:43:33 AM | ETH | DOWN | 87 sec | +0.114% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:43:14 AM | HYPE | UP | 1.8 min | -0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:39:51 AM | DOGE | DOWN | 5.2 min | +0.338% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:39:35 AM | XRP | DOWN | 5.4 min | +0.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:37:57 AM | BNB | DOWN | 7.0 min | +0.306% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:29:40 AM | HYPE | UP | 19 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/20 2:29:08 AM | BNB | UP | 52 sec | -0.189% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 2:27:41 AM | BTC | DOWN | 2.3 min | +0.254% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 2:27:41 AM | SOL | DOWN | 2.3 min | +0.322% | 0¢ | ❌ Lost | $0.00 |
| 12/20 2:27:41 AM | ETH | DOWN | 2.3 min | +0.390% | 0¢ | ❌ Lost | $0.00 |
| 12/20 2:27:41 AM | DOGE | DOWN | 2.3 min | +0.489% | 0¢ | ❌ Lost | $0.00 |
| 12/20 2:27:06 AM | ZEC | DOWN | 2.9 min | +0.223% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:25:45 AM | XRP | DOWN | 4.2 min | +0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:25:29 AM | NEAR | DOWN | 4.5 min | +0.278% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:13:49 AM | ZEC | UP | 70 sec | -0.308% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 2:11:32 AM | HYPE | UP | 3.5 min | -0.244% | 3¢ | ❌ Lost | -$0.15 |
| 12/20 2:11:32 AM | BNB | UP | 3.5 min | -0.299% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
