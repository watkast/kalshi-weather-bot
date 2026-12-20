# 15-Minute 1¢ Study

*Updated Sun Dec 20, 7:55 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6045 finished bets | 1% | $200.45 | +31% | +3.32¢ | $80.25 / $120.20 |

*Expect about **73 buys a day** (~$10.88/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5753 | $119.00 | +20% |
| Volatility model ≥ 2%, hold to the close | 11358 | -$29.65 | -2% |
| Momentum model ≥ 2%, hold to the close | 9444 | -$44.65 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85200 | 85119 | 320 (0%) | 1.07% | -$5,785.55 (-56%) | Hold to the close: -$5,785.55 (-56%) |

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
| Volatility model | 49884 | 4.5% | 0.4% (204) | -644% | ❌ Worse |
| Momentum model | 49884 | 4.4% | 0.4% (204) | -668% | ❌ Worse |
| Mean-reversion model | 49884 | 7.9% | 0.4% (204) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49884 | 204 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11358 | 94 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6045 | 61 | +31% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3505 | 38 | +62% | -64% | -64% | -60% |
| Momentum model ≥ 2% | 9444 | 73 | -4% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5753 | 52 | +20% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3751 | 34 | +32% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20561 | 133 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14331 | 109 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9468 | 79 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50140 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85119 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 320 | 0% | -$5,785.55 | -56% | — |
| Sell at 2¢ | 3599 | 4% | -$8,951.81 | -87% | 47 sec |
| Sell at 3¢ | 2412 | 3% | -$8,946.87 | -87% | 49 sec |
| Sell at 5¢ | 1617 | 2% | -$8,808.50 | -86% | 63 sec |
| Sell at 10¢ | 968 | 1% | -$8,493.47 | -83% | 65 sec |
| Sell at 25¢ | 527 | 1% | -$7,835.18 | -76% | 80 sec |
| Sell at 50¢ | 334 | 0% | -$7,073.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4815 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27819 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20770 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31701 | 83 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5601 | 20 | 5% | 2% | -53% | -88% | -87% |
| ZEC | 5600 | 26 | 5% | 2% | -38% | -87% | -87% |
| SOL | 5585 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5583 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5582 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5573 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5547 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5540 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5529 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 43061 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42058 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6795 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7599 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12106 | 42 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16201 | 75 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7380 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19778 | 90 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20551 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,378 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 7:43:17 AM | HYPE | UP | 1.7 min | -0.483% | 1¢ | ❌ Lost | $0.00 |
| 12/20 7:42:29 AM | NEAR | UP | 2.5 min | -0.751% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:42:08 AM | ZEC | UP | 2.9 min | -0.889% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:41:21 AM | XRP | UP | 3.6 min | -0.472% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:41:02 AM | SOL | UP | 4.0 min | -0.566% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:41:02 AM | BTC | UP | 4.0 min | -0.481% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:40:46 AM | DOGE | UP | 4.2 min | -0.631% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:40:30 AM | ETH | UP | 4.5 min | -0.662% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:40:30 AM | BNB | UP | 4.5 min | -0.493% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:29:46 AM | ETH | UP | 14 sec | -0.069% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:29:46 AM | DOGE | UP | 14 sec | -0.092% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:29:27 AM | SOL | DOWN | 32 sec | +0.056% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:29:27 AM | BTC | UP | 32 sec | -0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/20 7:28:55 AM | HYPE | UP | 64 sec | -0.281% | 0¢ | ❌ Lost | $0.00 |
| 12/20 7:28:55 AM | NEAR | UP | 64 sec | -0.279% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 7:27:48 AM | ZEC | UP | 2.2 min | -0.718% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:08:01 AM | BNB | UP | 7.0 min | -1.260% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:08:01 AM | ZEC | UP | 7.0 min | -2.015% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:07:47 AM | NEAR | UP | 7.2 min | -1.935% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:07:47 AM | XRP | UP | 7.2 min | -1.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:07:31 AM | BTC | UP | 7.5 min | -1.256% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:06:15 AM | HYPE | UP | 8.7 min | -1.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:05:29 AM | ETH | UP | 9.5 min | -1.860% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:05:29 AM | SOL | UP | 9.5 min | -1.894% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 7:05:29 AM | DOGE | UP | 9.5 min | -1.826% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 6:59:55 AM | XRP | UP | 5 sec | -0.113% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:59:39 AM | ETH | UP | 21 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:59:25 AM | BNB | DOWN | 35 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:59:25 AM | HYPE | DOWN | 35 sec | +0.068% | 0¢ | ❌ Lost | $0.00 |
| 12/20 6:59:25 AM | NEAR | DOWN | 35 sec | +0.104% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
