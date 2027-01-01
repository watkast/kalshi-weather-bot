# 15-Minute 1¢ Study

*Updated Thu Dec 31, 5:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6883 finished bets | 1% | $138.60 | +19% | +2.01¢ | $119.40 / $19.20 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6497 | $71.40 | +10% |
| Momentum model ≥ 2%, hold to the close | 10690 | -$114.30 | -9% |
| Volatility model ≥ 2%, hold to the close | 13003 | -$127.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98457 | 98366 | 378 (0%) | 1.07% | -$6,553.65 (-55%) | Hold to the close: -$6,553.65 (-55%) |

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
| Volatility model | 57252 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 57252 | 4.3% | 0.4% (231) | -661% | ❌ Worse |
| Mean-reversion model | 57252 | 7.9% | 0.4% (231) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57252 | 231 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 13003 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6883 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3977 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10690 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6497 | 54 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4214 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23684 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16560 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10929 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57511 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23295 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98366 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,553.65 | -55% | — |
| Sell at 2¢ | 4277 | 4% | -$10,215.63 | -86% | 47 sec |
| Sell at 3¢ | 2866 | 3% | -$10,181.91 | -86% | 49 sec |
| Sell at 5¢ | 1899 | 2% | -$10,009.30 | -84% | 63 sec |
| Sell at 10¢ | 1122 | 1% | -$9,591.83 | -81% | 66 sec |
| Sell at 25¢ | 604 | 1% | -$8,838.41 | -75% | 82 sec |
| Sell at 50¢ | 384 | 0% | -$7,951.65 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5879 | 25 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 32403 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23694 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36374 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6422 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6415 | 24 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6410 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6400 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6397 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6396 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6362 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6359 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6350 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3380 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2832 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1997 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49736 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48630 | 170 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7627 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8640 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13955 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18913 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8314 | 34 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 23114 | 109 | 5% | 2% | -46% | -85% | -84% |
| Afternoon (12–6pm) | 23771 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,610 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 5:44:04 PM | SOL | UP | 56 sec | -0.118% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:43:48 PM | HYPE | UP | 72 sec | -0.217% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:43:48 PM | XRP | UP | 72 sec | -0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:42:49 PM | BTC | UP | 2.2 min | -0.311% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:42:49 PM | DOGE | UP | 2.2 min | -0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:42:33 PM | BNB | UP | 2.4 min | -0.246% | 1¢ | ❌ Lost | $0.00 |
| 12/31 5:42:33 PM | ETH | UP | 2.4 min | -0.205% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:42:16 PM | ZEC | UP | 2.7 min | -0.627% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:41:33 PM | NEAR | UP | 3.4 min | -0.423% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:29:28 PM | BNB | DOWN | 32 sec | +0.060% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:29:28 PM | BTC | DOWN | 32 sec | +0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:29:12 PM | SOL | UP | 48 sec | -0.102% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:28:40 PM | BRENT | UP | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:28:40 PM | XRP | DOWN | 79 sec | +0.095% | 2¢ | ❌ Lost | -$0.15 |
| 12/31 5:28:24 PM | DOGE | UP | 1.6 min | -0.143% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:27:52 PM | NEAR | UP | 2.1 min | -0.374% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:27:52 PM | WTI | UP | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:27:43 PM | ETH | UP | 2.3 min | -0.184% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:27:04 PM | ZEC | UP | 2.9 min | -0.530% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:13:46 PM | BTC | DOWN | 73 sec | +0.063% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:13:10 PM | BNB | DOWN | 1.8 min | +0.134% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:13:10 PM | BRENT | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:13:10 PM | DOGE | DOWN | 1.8 min | +0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:12:35 PM | HYPE | DOWN | 2.4 min | +0.290% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:12:35 PM | WTI | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:12:13 PM | XRP | DOWN | 2.8 min | +0.149% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:11:57 PM | NEAR | DOWN | 3.0 min | +0.348% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:11:57 PM | SOL | DOWN | 3.0 min | +0.248% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:10:57 PM | ETH | DOWN | 4.0 min | +0.207% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:09:41 PM | ZEC | DOWN | 5.3 min | +0.788% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
