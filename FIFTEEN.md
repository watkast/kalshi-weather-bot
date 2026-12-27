# 15-Minute 1¢ Study

*Updated Sat Dec 26, 5:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6544 finished bets | 1% | $160.00 | +23% | +2.44¢ | $96.15 / $63.85 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6192 | $87.85 | +13% |
| Volatility model ≥ 2%, hold to the close | 12318 | -$74.25 | -5% |
| Momentum model ≥ 2%, hold to the close | 10170 | -$111.95 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92433 | 92344 | 346 (0%) | 1.07% | -$6,276.55 (-56%) | Hold to the close: -$6,276.55 (-56%) |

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
| Volatility model | 54094 | 4.5% | 0.4% (220) | -643% | ❌ Worse |
| Momentum model | 54094 | 4.4% | 0.4% (220) | -668% | ❌ Worse |
| Mean-reversion model | 54094 | 7.9% | 0.4% (220) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54094 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12318 | 99 | -5% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6544 | 62 | +23% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3789 | 39 | +54% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10170 | 74 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6192 | 53 | +13% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4028 | 35 | +27% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22349 | 144 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15592 | 118 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10292 | 85 | -6% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54352 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92344 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,276.55 | -56% | — |
| Sell at 2¢ | 3949 | 4% | -$9,645.81 | -87% | 47 sec |
| Sell at 3¢ | 2636 | 3% | -$9,644.51 | -87% | 49 sec |
| Sell at 5¢ | 1747 | 2% | -$9,509.00 | -86% | 63 sec |
| Sell at 10¢ | 1038 | 1% | -$9,158.77 | -82% | 66 sec |
| Sell at 25¢ | 566 | 1% | -$8,449.09 | -76% | 80 sec |
| Sell at 50¢ | 361 | 0% | -$7,619.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5326 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30220 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22423 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34360 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6071 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6068 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6058 | 27 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6048 | 24 | 5% | 2% | -48% | -87% | -87% |
| BNB | 6047 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6044 | 19 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6010 | 21 | 4% | 2% | -55% | -88% | -88% |
| BTC | 6008 | 32 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 5998 | 23 | 5% | 2% | -49% | -86% | -87% |
| WTI | 3183 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2641 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1807 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46634 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45710 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7282 | 27 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 8187 | 33 | 3% | 1% | -32% | -90% | -89% |
| 0.1–0.2% | 13159 | 45 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17720 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7943 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23108 | 65 | 4% | 2% | -68% | -88% | -88% |
| Morning (6am–12pm) | 21670 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22447 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25119 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,556 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 5:14:46 PM | XRP | DOWN | 14 sec | -0.012% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:14:30 PM | NEAR | UP | 30 sec | -0.129% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:14:30 PM | ZEC | DOWN | 30 sec | +0.015% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 5:14:14 PM | SOL | DOWN | 45 sec | +0.127% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:13:44 PM | ETH | DOWN | 75 sec | +0.064% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:13:28 PM | BTC | DOWN | 1.5 min | +0.110% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:13:13 PM | HYPE | UP | 1.8 min | -0.145% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:12:59 PM | DOGE | UP | 2.0 min | -0.160% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 5:11:56 PM | BNB | DOWN | 3.0 min | +0.051% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:59:46 PM | BNB | DOWN | 14 sec | -0.015% | 0¢ | ❌ Lost | $0.00 |
| 12/26 4:59:46 PM | BTC | DOWN | 14 sec | +0.041% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 4:59:30 PM | DOGE | DOWN | 30 sec | +0.016% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 4:59:30 PM | XRP | DOWN | 30 sec | +0.025% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 4:59:15 PM | ZEC | DOWN | 45 sec | +0.110% | 0¢ | ❌ Lost | $0.00 |
| 12/26 4:58:43 PM | NEAR | UP | 77 sec | -0.169% | 0¢ | ❌ Lost | $0.00 |
| 12/26 4:58:17 PM | HYPE | DOWN | 1.7 min | +0.101% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:57:41 PM | SOL | UP | 2.3 min | -0.138% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 4:44:35 PM | BTC | DOWN | 25 sec | +0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/26 4:44:35 PM | DOGE | UP | 25 sec | -0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/26 4:44:35 PM | SOL | DOWN | 25 sec | +0.010% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:43:24 PM | ETH | DOWN | 1.6 min | +0.100% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:42:44 PM | BNB | DOWN | 2.2 min | +0.088% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:42:28 PM | XRP | DOWN | 2.5 min | +0.100% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:41:23 PM | HYPE | DOWN | 3.6 min | +0.201% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:41:23 PM | NEAR | DOWN | 3.6 min | +0.307% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 4:29:28 PM | ZEC | DOWN | 32 sec | +0.098% | 0¢ | ❌ Lost | $0.00 |
| 12/26 4:29:20 PM | NEAR | UP | 40 sec | -0.116% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:28:37 PM | BTC | DOWN | 82 sec | +0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:28:37 PM | DOGE | DOWN | 82 sec | +0.074% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 4:28:07 PM | SOL | DOWN | 1.9 min | +0.148% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
