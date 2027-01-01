# 15-Minute 1¢ Study

*Updated Fri Jan 1, 10:23 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6934 finished bets | 1% | $132.75 | +18% | +1.91¢ | $130.55 / $2.20 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6543 | $66.60 | +10% |
| Momentum model ≥ 2%, hold to the close | 10767 | -$108.85 | -9% |
| Volatility model ≥ 2%, hold to the close | 13103 | -$139.10 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98916 | 98825 | 381 (0%) | 1.07% | -$6,555.30 (-55%) | Hold to the close: -$6,555.30 (-55%) |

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
| Volatility model | 57668 | 4.4% | 0.4% (233) | -639% | ❌ Worse |
| Momentum model | 57668 | 4.3% | 0.4% (233) | -663% | ❌ Worse |
| Mean-reversion model | 57668 | 7.9% | 0.4% (233) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57668 | 233 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13103 | 101 | -9% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6934 | 63 | +18% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 4009 | 39 | +46% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10767 | 79 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6543 | 54 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4246 | 35 | +21% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23849 | 147 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16669 | 120 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 11010 | 85 | -12% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57927 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23338 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98825 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 381 | 0% | -$6,555.30 | -55% | — |
| Sell at 2¢ | 4311 | 4% | -$10,250.44 | -86% | 47 sec |
| Sell at 3¢ | 2888 | 3% | -$10,216.98 | -86% | 49 sec |
| Sell at 5¢ | 1912 | 2% | -$10,044.50 | -84% | 63 sec |
| Sell at 10¢ | 1129 | 1% | -$9,626.31 | -81% | 67 sec |
| Sell at 25¢ | 606 | 1% | -$8,861.44 | -75% | 82 sec |
| Sell at 50¢ | 386 | 0% | -$7,967.80 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5927 | 26 | 11% | 4% | -59% | -81% | -82% |
| 2–5 min | 32537 | 165 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23770 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36575 | 102 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6466 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6462 | 25 | 5% | 2% | -49% | -88% | -87% |
| ETH | 6457 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6446 | 28 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6444 | 25 | 5% | 2% | -49% | -86% | -86% |
| DOGE | 6442 | 20 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6409 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6404 | 33 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 6397 | 25 | 5% | 2% | -48% | -86% | -86% |
| WTI | 3405 | 14 | 4% | 2% | -48% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2835 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 2012 | 7 | 3% | 1% | -68% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49948 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48877 | 173 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7685 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8708 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 14091 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 19033 | 89 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8348 | 35 | 8% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24543 | 74 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 23289 | 111 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23782 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27211 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,672 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 1/1 10:14:50 AM | BRENT | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 1/1 10:14:34 AM | WTI | DOWN | 26 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:09:33 AM | BTC | DOWN | 5.4 min | +0.340% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:08:42 AM | HYPE | DOWN | 6.3 min | +0.970% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:08:11 AM | BNB | DOWN | 6.8 min | +0.302% | 2¢ | ❌ Lost | -$0.15 |
| 1/1 10:08:11 AM | ETH | DOWN | 6.8 min | +0.567% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:08:11 AM | NEAR | DOWN | 6.8 min | +1.167% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:08:11 AM | SOL | DOWN | 6.8 min | +0.518% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:07:53 AM | XRP | DOWN | 7.1 min | +0.467% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:07:37 AM | DOGE | DOWN | 7.4 min | +0.429% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:07:37 AM | ZEC | DOWN | 7.4 min | +1.226% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:59:34 AM | NEAR | DOWN | 25 sec | +0.206% | 0¢ | ❌ Lost | $0.00 |
| 1/1 9:59:34 AM | WTI | DOWN | 25 sec | — | 0¢ | ❌ Lost | $0.00 |
| 1/1 9:59:02 AM | ZEC | DOWN | 57 sec | +0.110% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:58:46 AM | DOGE | DOWN | 74 sec | +0.065% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 9:57:54 AM | HYPE | DOWN | 2.1 min | +0.251% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:57:03 AM | SOL | DOWN | 3.0 min | +0.221% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:56:47 AM | BTC | DOWN | 3.2 min | +0.169% | 2¢ | ❌ Lost | -$0.15 |
| 1/1 9:55:36 AM | BNB | DOWN | 4.4 min | +0.162% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:55:21 AM | ETH | DOWN | 4.7 min | +0.215% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:55:21 AM | XRP | DOWN | 4.7 min | +0.187% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:44:33 AM | HYPE | UP | 26 sec | -0.101% | 0¢ | ❌ Lost | $0.00 |
| 1/1 9:44:17 AM | BRENT | DOWN | 42 sec | — | 3¢ | ❌ Lost | -$0.15 |
| 1/1 9:44:17 AM | WTI | DOWN | 42 sec | — | 11¢ | ✅ Won | $13.85 |
| 1/1 9:43:45 AM | ZEC | UP | 75 sec | -0.353% | 0¢ | ❌ Lost | $0.00 |
| 1/1 9:42:15 AM | XRP | UP | 2.7 min | -0.173% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:41:59 AM | BNB | UP | 3.0 min | -0.188% | 0¢ | ❌ Lost | $0.00 |
| 1/1 9:41:59 AM | BTC | UP | 3.0 min | -0.203% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:41:43 AM | NEAR | UP | 3.3 min | -0.751% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 9:39:04 AM | ETH | UP | 5.9 min | -0.349% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
