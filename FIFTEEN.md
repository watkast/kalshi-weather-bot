# 15-Minute 1¢ Study

*Updated Thu Dec 31, 7:30 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6892 finished bets | 1% | $137.55 | +18% | +2.00¢ | $132.80 / $4.75 |

*Expect about **73 buys a day** (~$10.91/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6506 | $70.50 | +10% |
| Momentum model ≥ 2%, hold to the close | 10706 | -$116.10 | -10% |
| Volatility model ≥ 2%, hold to the close | 13023 | -$129.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98525 | 98434 | 378 (0%) | 1.07% | -$6,560.10 (-55%) | Hold to the close: -$6,560.10 (-55%) |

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
| Volatility model | 57314 | 4.4% | 0.4% (231) | -638% | ❌ Worse |
| Momentum model | 57314 | 4.3% | 0.4% (231) | -662% | ❌ Worse |
| Mean-reversion model | 57314 | 7.9% | 0.4% (231) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57314 | 231 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13023 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6892 | 63 | +18% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3983 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10706 | 78 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6506 | 54 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4220 | 35 | +21% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23705 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16575 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10939 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57573 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23301 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98434 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,560.10 | -55% | — |
| Sell at 2¢ | 4284 | 4% | -$10,220.26 | -86% | 47 sec |
| Sell at 3¢ | 2871 | 3% | -$10,186.41 | -86% | 49 sec |
| Sell at 5¢ | 1902 | 2% | -$10,013.80 | -84% | 63 sec |
| Sell at 10¢ | 1123 | 1% | -$9,596.97 | -81% | 66 sec |
| Sell at 25¢ | 604 | 1% | -$8,844.86 | -75% | 82 sec |
| Sell at 50¢ | 384 | 0% | -$7,958.10 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5883 | 25 | 11% | 4% | -60% | -81% | -82% |
| 2–5 min | 32425 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23701 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36409 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6429 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6422 | 24 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6417 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6407 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6404 | 25 | 5% | 2% | -49% | -86% | -86% |
| DOGE | 6403 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6369 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6365 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6357 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3384 | 13 | 4% | 2% | -52% | -75% | -76% |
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
| BRENT | 1999 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49773 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48661 | 170 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7631 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8649 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13979 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18935 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8317 | 34 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 23114 | 109 | 5% | 2% | -46% | -85% | -84% |
| Afternoon (12–6pm) | 23782 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27051 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,618 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 7:29:49 PM | XRP | UP | 11 sec | -0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/31 7:29:25 PM | BNB | UP | 35 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/31 7:29:25 PM | BTC | UP | 35 sec | -0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:29:25 PM | ETH | UP | 35 sec | -0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/31 7:29:25 PM | NEAR | UP | 35 sec | -0.214% | 0¢ | ❌ Lost | $0.00 |
| 12/31 7:29:25 PM | ZEC | UP | 35 sec | -0.167% | 0¢ | ❌ Lost | $0.00 |
| 12/31 7:28:53 PM | DOGE | UP | 67 sec | -0.147% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:26:27 PM | HYPE | DOWN | 3.5 min | +0.241% | 3¢ | ❌ Lost | -$0.15 |
| 12/31 7:26:27 PM | SOL | DOWN | 3.5 min | +0.222% | 3¢ | ❌ Lost | -$0.15 |
| 12/31 7:14:25 PM | ZEC | DOWN | 35 sec | +0.119% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:14:09 PM | NEAR | DOWN | 51 sec | +0.069% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:12:55 PM | BTC | DOWN | 2.1 min | +0.122% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:12:55 PM | SOL | DOWN | 2.1 min | +0.204% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:12:55 PM | XRP | DOWN | 2.1 min | +0.163% | 0¢ | ❌ Lost | $0.00 |
| 12/31 7:12:39 PM | ETH | DOWN | 2.4 min | +0.189% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:12:15 PM | HYPE | DOWN | 2.8 min | +0.233% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:11:59 PM | DOGE | DOWN | 3.0 min | +0.233% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:07:53 PM | BNB | DOWN | 7.1 min | +0.303% | 12¢ | ❌ Lost | -$0.15 |
| 12/31 6:59:56 PM | HYPE | UP | 3 sec | -0.163% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:59:41 PM | BNB | DOWN | 19 sec | -0.059% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:59:25 PM | BTC | DOWN | 35 sec | +0.072% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:59:25 PM | NEAR | UP | 35 sec | -0.185% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:59:25 PM | ZEC | UP | 35 sec | -0.337% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:58:42 PM | DOGE | DOWN | 78 sec | +0.081% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:58:19 PM | SOL | DOWN | 1.7 min | +0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:53:52 PM | ETH | DOWN | 6.1 min | +0.318% | 5¢ | ❌ Lost | -$0.15 |
| 12/31 6:53:52 PM | XRP | DOWN | 6.1 min | +0.258% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:44:56 PM | WTI | DOWN | 3 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:44:56 PM | ZEC | DOWN | 3 sec | +0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:44:40 PM | HYPE | DOWN | 20 sec | +0.005% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
