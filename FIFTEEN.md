# 15-Minute 1¢ Study

*Updated Sat Dec 19, 6:34 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5920 finished bets | 1% | $214.85 | +34% | +3.63¢ | $86.25 / $128.60 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5645 | $131.45 | +22% |
| Volatility model ≥ 2%, hold to the close | 11167 | -$7.15 | -1% |
| Momentum model ≥ 2%, hold to the close | 9290 | -$26.65 | -3% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84558 | 84478 | 318 (0%) | 1.07% | -$5,745.75 (-56%) | Hold to the close: -$5,745.75 (-56%) |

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
| Volatility model | 49287 | 4.5% | 0.4% (202) | -635% | ❌ Worse |
| Momentum model | 49287 | 4.4% | 0.4% (202) | -658% | ❌ Worse |
| Mean-reversion model | 49287 | 7.9% | 0.4% (202) | -778% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49287 | 202 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11167 | 94 | -1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5920 | 61 | +34% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3412 | 38 | +67% | -64% | -63% | -59% |
| Momentum model ≥ 2% | 9290 | 73 | -3% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5645 | 52 | +22% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3674 | 34 | +35% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20265 | 132 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14101 | 108 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9299 | 79 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49499 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84478 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 318 | 0% | -$5,745.75 | -56% | — |
| Sell at 2¢ | 3569 | 4% | -$8,891.81 | -87% | 47 sec |
| Sell at 3¢ | 2395 | 3% | -$8,885.70 | -87% | 49 sec |
| Sell at 5¢ | 1607 | 2% | -$8,747.20 | -86% | 63 sec |
| Sell at 10¢ | 964 | 1% | -$8,430.91 | -83% | 65 sec |
| Sell at 25¢ | 524 | 1% | -$7,777.31 | -76% | 80 sec |
| Sell at 50¢ | 332 | 0% | -$7,018.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4763 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27592 | 143 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20631 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31478 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5532 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5527 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5516 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5511 | 25 | 7% | 3% | -42% | -82% | -82% |
| DOGE | 5510 | 17 | 5% | 2% | -60% | -86% | -86% |
| BNB | 5501 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5478 | 20 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5467 | 28 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5457 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 42770 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41708 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6718 | 26 | 2% | 1% | -27% | -80% | -80% |
| 0.05–0.1% | 7497 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 11932 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16023 | 74 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7314 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21145 | 63 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19528 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20444 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23361 | 64 | 4% | 2% | -68% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,280 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/19 6:29:04 AM | BNB | UP | 55 sec | -0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/19 6:29:04 AM | HYPE | UP | 55 sec | -0.126% | 0¢ | ❌ Lost | $0.00 |
| 12/19 6:29:04 AM | DOGE | DOWN | 55 sec | +0.160% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:28:32 AM | XRP | UP | 87 sec | -0.150% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 6:27:42 AM | ETH | UP | 2.3 min | -0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:26:36 AM | SOL | UP | 3.4 min | -0.246% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:25:45 AM | ZEC | UP | 4.2 min | -0.415% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:24:36 AM | NEAR | UP | 5.4 min | -0.387% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:14:31 AM | ZEC | UP | 28 sec | -0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:13:58 AM | ETH | DOWN | 62 sec | +0.103% | 0¢ | ❌ Lost | $0.00 |
| 12/19 6:13:25 AM | NEAR | UP | 1.6 min | -0.195% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:13:07 AM | HYPE | DOWN | 1.9 min | +0.200% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:13:07 AM | SOL | DOWN | 1.9 min | +0.169% | 5¢ | ❌ Lost | $0.00 |
| 12/19 6:12:18 AM | XRP | DOWN | 2.7 min | +0.176% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:11:45 AM | BNB | DOWN | 3.2 min | +0.110% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:10:56 AM | DOGE | DOWN | 4.1 min | +0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 6:10:40 AM | BTC | DOWN | 4.3 min | +0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:59:13 AM | SOL | DOWN | 46 sec | +0.083% | 0¢ | ❌ Lost | $0.00 |
| 12/19 5:59:13 AM | ZEC | DOWN | 46 sec | +0.063% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:58:41 AM | BTC | DOWN | 78 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:58:41 AM | BNB | DOWN | 78 sec | +0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:58:41 AM | DOGE | DOWN | 78 sec | +0.126% | 2¢ | ❌ Lost | $0.00 |
| 12/19 5:57:02 AM | XRP | DOWN | 3.0 min | +0.176% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:56:46 AM | ETH | DOWN | 3.2 min | +0.252% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:55:55 AM | NEAR | DOWN | 4.1 min | +0.271% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:54:35 AM | HYPE | DOWN | 5.4 min | +0.403% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 5:44:34 AM | BTC | DOWN | 25 sec | +0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/19 5:44:34 AM | BNB | DOWN | 25 sec | +0.004% | 0¢ | ❌ Lost | $0.00 |
| 12/19 5:44:34 AM | DOGE | DOWN | 25 sec | -0.032% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 5:44:15 AM | NEAR | DOWN | 45 sec | +0.088% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
