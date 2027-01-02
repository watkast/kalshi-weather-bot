# 15-Minute 1¢ Study

*Updated Sat Jan 2, 8:01 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟡 **Unproven.** Profitable overall, but not in both the earlier and later halves of the data.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 7010 finished bets | 1% | $123.60 | +16% | +1.76¢ | $125.90 / -$2.30 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6612 | $58.95 | +8% |
| Momentum model ≥ 2%, hold to the close | 10884 | -$122.20 | -10% |
| Volatility model ≥ 2%, hold to the close | 13250 | -$156.95 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 99463 | 99372 | 381 (0%) | 1.07% | -$6,611.85 (-55%) | Hold to the close: -$6,611.85 (-55%) |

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
| Volatility model | 58205 | 4.4% | 0.4% (233) | -641% | ❌ Worse |
| Momentum model | 58205 | 4.3% | 0.4% (233) | -665% | ❌ Worse |
| Mean-reversion model | 58205 | 7.9% | 0.4% (233) | -789% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 58205 | 233 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13250 | 101 | -10% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 7010 | 63 | +16% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 4043 | 39 | +44% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10884 | 79 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6612 | 54 | +8% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4281 | 35 | +20% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 24101 | 147 | -33% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16844 | 120 | -21% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 11121 | 85 | -13% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 58464 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23348 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 99372 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 381 | 0% | -$6,611.85 | -55% | — |
| Sell at 2¢ | 4344 | 4% | -$10,298.41 | -86% | 47 sec |
| Sell at 3¢ | 2911 | 3% | -$10,264.56 | -86% | 49 sec |
| Sell at 5¢ | 1929 | 2% | -$10,090.00 | -84% | 63 sec |
| Sell at 10¢ | 1140 | 1% | -$9,668.45 | -81% | 67 sec |
| Sell at 25¢ | 608 | 1% | -$8,911.37 | -75% | 81 sec |
| Sell at 50¢ | 387 | 0% | -$8,017.60 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5974 | 26 | 11% | 4% | -59% | -81% | -82% |
| 2–5 min | 32735 | 165 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23909 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36738 | 102 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6529 | 27 | 5% | 2% | -44% | -87% | -87% |
| HYPE | 6522 | 25 | 5% | 2% | -49% | -88% | -87% |
| ETH | 6516 | 28 | 7% | 3% | -45% | -82% | -82% |
| BNB | 6505 | 28 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6502 | 20 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6502 | 25 | 5% | 2% | -49% | -86% | -86% |
| XRP | 6467 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6464 | 33 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 6457 | 25 | 5% | 2% | -48% | -86% | -86% |
| WTI | 3409 | 14 | 4% | 2% | -48% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2836 | 12 | 3% | 1% | -61% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 2017 | 7 | 3% | 1% | -68% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 50259 | 208 | 5% | 2% | -52% | -86% | -86% |
| DOWN (bought NO) | 49113 | 173 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7719 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8767 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 14217 | 51 | 4% | 2% | -51% | -89% | -88% |
| 0.2–0.5% | 19259 | 89 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 8440 | 35 | 8% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24654 | 74 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 23394 | 111 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23916 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27408 | 83 | 4% | 2% | -65% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,755 |
| Time from buy to best bounce (bounced bets) | 58 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 1/2 7:59:48 AM | BNB | UP | 12 sec | -0.090% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:59:48 AM | ZEC | DOWN | 12 sec | -0.032% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:59:25 AM | DOGE | UP | 34 sec | -0.101% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:59:09 AM | XRP | UP | 50 sec | -0.070% | 0¢ | ❌ Lost | -$0.15 |
| 1/2 7:58:53 AM | SOL | UP | 66 sec | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:57:27 AM | BTC | UP | 2.5 min | -0.208% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:57:27 AM | ETH | UP | 2.5 min | -0.246% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:56:32 AM | NEAR | DOWN | 3.5 min | +0.939% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:55:15 AM | HYPE | DOWN | 4.7 min | +0.400% | 2¢ | ❌ Lost | -$0.15 |
| 1/2 7:44:44 AM | BNB | UP | 15 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:44:28 AM | DOGE | UP | 31 sec | -0.150% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:44:28 AM | XRP | DOWN | 31 sec | +0.042% | 0¢ | ❌ Lost | -$0.15 |
| 1/2 7:44:12 AM | NEAR | UP | 47 sec | -0.115% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:43:56 AM | ETH | UP | 64 sec | -0.227% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:43:19 AM | ZEC | UP | 1.7 min | -0.396% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:43:03 AM | BTC | DOWN | 1.9 min | +0.163% | 10¢ | ❌ Lost | -$0.15 |
| 1/2 7:42:45 AM | HYPE | DOWN | 2.2 min | +0.312% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:29:35 AM | HYPE | DOWN | 25 sec | +0.118% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:29:19 AM | DOGE | UP | 41 sec | -0.129% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:29:19 AM | SOL | DOWN | 41 sec | +0.106% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:28:48 AM | BNB | DOWN | 71 sec | +0.160% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:28:48 AM | BTC | DOWN | 71 sec | +0.138% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:28:48 AM | ETH | DOWN | 71 sec | +0.159% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:28:48 AM | ZEC | DOWN | 71 sec | +0.282% | 0¢ | ❌ Lost | -$0.15 |
| 1/2 7:25:13 AM | NEAR | DOWN | 4.8 min | +0.991% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:14:04 AM | ZEC | UP | 56 sec | -0.319% | 0¢ | ❌ Lost | $0.00 |
| 1/2 7:13:33 AM | HYPE | UP | 86 sec | -0.188% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:13:33 AM | NEAR | UP | 86 sec | -0.579% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:08:37 AM | BNB | UP | 6.4 min | -0.943% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 7:08:37 AM | BTC | UP | 6.4 min | -0.742% | 7¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
