# 15-Minute 1¢ Study

*Updated Thu Dec 24, 11:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6365 finished bets | 1% | $180.55 | +26% | +2.84¢ | $92.20 / $88.35 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6048 | $103.30 | +16% |
| Volatility model ≥ 2%, hold to the close | 11994 | -$48.20 | -3% |
| Momentum model ≥ 2%, hold to the close | 9932 | -$83.90 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91014 | 90925 | 342 (0%) | 1.07% | -$6,176.70 (-56%) | Hold to the close: -$6,176.70 (-56%) |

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
| Volatility model | 52785 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 52785 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 52785 | 7.9% | 0.4% (217) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52785 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11994 | 98 | -3% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6365 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3688 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9932 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6048 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3930 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21779 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15184 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10021 | 85 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53043 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21638 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 90925 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,176.70 | -56% | — |
| Sell at 2¢ | 3875 | 4% | -$9,523.20 | -87% | 47 sec |
| Sell at 3¢ | 2587 | 3% | -$9,521.77 | -87% | 49 sec |
| Sell at 5¢ | 1717 | 2% | -$9,386.65 | -86% | 63 sec |
| Sell at 10¢ | 1021 | 1% | -$9,039.19 | -82% | 65 sec |
| Sell at 25¢ | 555 | 1% | -$8,343.65 | -76% | 80 sec |
| Sell at 50¢ | 353 | 0% | -$7,531.95 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5207 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29736 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22094 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33873 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5925 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5922 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5912 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5906 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5901 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5900 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5864 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5861 | 30 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 5852 | 23 | 5% | 2% | -47% | -86% | -87% |
| WTI | 3140 | 11 | 4% | 2% | -56% | -78% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| NATGAS | 2617 | 11 | 3% | 1% | -61% | -81% | -80% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1764 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45960 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 44965 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7082 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7975 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12811 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17263 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7851 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22738 | 65 | 4% | 2% | -67% | -88% | -89% |
| Morning (6am–12pm) | 21251 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24880 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,372 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/24 11:44:49 PM | BRENT | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:44:49 PM | XRP | UP | 11 sec | -0.086% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:44:33 PM | DOGE | UP | 27 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:44:16 PM | BNB | UP | 43 sec | -0.006% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:44:16 PM | SOL | UP | 43 sec | -0.062% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:44:16 PM | WTI | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:44:16 PM | ZEC | UP | 43 sec | -0.196% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:43:50 PM | BTC | UP | 70 sec | -0.103% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:43:34 PM | ETH | UP | 86 sec | -0.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:43:34 PM | NEAR | UP | 86 sec | -0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:43:18 PM | HYPE | UP | 1.7 min | -0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:29:44 PM | HYPE | UP | 15 sec | -0.087% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:29:44 PM | NEAR | UP | 15 sec | -0.141% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:29:20 PM | DOGE | DOWN | 39 sec | +0.048% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:29:20 PM | WTI | DOWN | 39 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:29:04 PM | BRENT | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:29:04 PM | BTC | DOWN | 55 sec | +0.080% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:29:04 PM | ETH | DOWN | 55 sec | +0.103% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:29:04 PM | SOL | DOWN | 55 sec | +0.147% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:28:32 PM | ZEC | UP | 88 sec | -0.269% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:27:50 PM | BNB | DOWN | 2.1 min | +0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:27:50 PM | XRP | DOWN | 2.1 min | +0.306% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:29 PM | DOGE | UP | 30 sec | -0.040% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:29 PM | SOL | DOWN | 30 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:14:13 PM | ETH | DOWN | 46 sec | +0.069% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:14:13 PM | HYPE | DOWN | 46 sec | +0.165% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:14:13 PM | XRP | DOWN | 46 sec | +0.073% | 1¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:57 PM | NEAR | UP | 63 sec | -0.189% | 0¢ | ❌ Lost | -$0.15 |
| 12/24 11:13:57 PM | ZEC | DOWN | 63 sec | +0.484% | 0¢ | ❌ Lost | $0.00 |
| 12/24 11:12:59 PM | BNB | DOWN | 2.0 min | +0.107% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
