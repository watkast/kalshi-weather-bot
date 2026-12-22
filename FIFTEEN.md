# 15-Minute 1¢ Study

*Updated Tue Dec 22, 12:35 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6176 finished bets | 1% | $187.25 | +28% | +3.03¢ | $87.50 / $99.75 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5872 | $107.60 | +17% |
| Volatility model ≥ 2%, hold to the close | 11599 | -$28.80 | -2% |
| Momentum model ≥ 2%, hold to the close | 9636 | -$64.60 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87288 | 87199 | 329 (0%) | 1.07% | -$5,907.05 (-56%) | Hold to the close: -$5,907.05 (-56%) |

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
| Volatility model | 50931 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 50931 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 50931 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50931 | 211 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11599 | 96 | -2% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6176 | 61 | +28% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3577 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9636 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5872 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3818 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21011 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14632 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9662 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51188 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20641 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15370 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87199 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,907.05 | -56% | — |
| Sell at 2¢ | 3692 | 4% | -$9,175.13 | -87% | 47 sec |
| Sell at 3¢ | 2470 | 3% | -$9,171.75 | -87% | 49 sec |
| Sell at 5¢ | 1651 | 2% | -$9,033.90 | -86% | 63 sec |
| Sell at 10¢ | 990 | 1% | -$8,698.15 | -83% | 65 sec |
| Sell at 25¢ | 541 | 1% | -$8,022.34 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,231.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4948 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28508 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21258 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32471 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5721 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5714 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5701 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5699 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5697 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5692 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5662 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5654 | 30 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 5648 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2995 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2991 | 10 | 6% | 2% | -59% | -82% | -83% |
| SILVER | 2919 | 11 | 5% | 2% | -55% | -84% | -85% |
| PLATINUM | 2663 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2614 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2584 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2522 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2514 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2496 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2429 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2123 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2003 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1626 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 736 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 731 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 711 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 656 | 4 | 3% | 1% | -43% | -66% | -66% |
| USDMXN | 406 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 292 | 1 | 3% | 1% | -68% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44150 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43049 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6904 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7753 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12369 | 44 | 4% | 2% | -51% | -89% | -89% |
| 0.2–0.5% | 16603 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7499 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21891 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20377 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21001 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,363 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 12:29:27 AM | PLATINUM | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:29:27 AM | GOLD | UP | 33 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:29:27 AM | ZEC | UP | 33 sec | -0.097% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:29:11 AM | SILVER | UP | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:37 AM | USDMXN | DOWN | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:37 AM | COPPER | UP | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:21 AM | EURUSD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:21 AM | BTC | DOWN | 1.6 min | +0.143% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:21 AM | ETH | DOWN | 1.6 min | +0.126% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:21 AM | XRP | DOWN | 1.6 min | +0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:28:05 AM | SOL | DOWN | 1.9 min | +0.231% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:27:31 AM | USDJPY | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:26:59 AM | USDCAD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:26:43 AM | GBPUSD | UP | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:26:22 AM | BNB | DOWN | 3.6 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:26:22 AM | AUDUSD | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:26:06 AM | HYPE | DOWN | 3.9 min | +0.392% | 3¢ | ❌ Lost | -$0.15 |
| 12/22 12:25:34 AM | DOGE | DOWN | 4.4 min | +0.424% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:32 AM | BRENT | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:32 AM | SOL | DOWN | 28 sec | +0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:14:32 AM | AUDUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:32 AM | USDJPY | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:00 AM | PALLADIUM | UP | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:00 AM | BTC | UP | 60 sec | -0.142% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:14:00 AM | USDMXN | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:13:45 AM | NEAR | UP | 74 sec | -0.291% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:13:26 AM | GOLD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:13:10 AM | DOGE | DOWN | 1.8 min | +0.252% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:12:39 AM | GBPUSD | DOWN | 2.3 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 12:12:16 AM | USDCAD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
