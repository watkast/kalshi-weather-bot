# 15-Minute 1¢ Study

*Updated Tue Dec 22, 4:39 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6222 finished bets | 1% | $182.15 | +27% | +2.93¢ | $84.95 / $97.20 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5910 | $103.70 | +17% |
| Volatility model ≥ 2%, hold to the close | 11689 | -$39.45 | -3% |
| Momentum model ≥ 2%, hold to the close | 9710 | -$72.70 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88224 | 88135 | 334 (0%) | 1.07% | -$5,953.15 (-56%) | Hold to the close: -$5,953.15 (-56%) |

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
| Volatility model | 51349 | 4.5% | 0.4% (214) | -634% | ❌ Worse |
| Momentum model | 51349 | 4.4% | 0.4% (214) | -659% | ❌ Worse |
| Mean-reversion model | 51349 | 7.9% | 0.4% (214) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51349 | 214 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11689 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6222 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3598 | 38 | +58% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9710 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5910 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3841 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21193 | 140 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14764 | 115 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9749 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51606 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20899 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15630 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88135 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 334 | 0% | -$5,953.15 | -56% | — |
| Sell at 2¢ | 3741 | 4% | -$9,278.49 | -87% | 47 sec |
| Sell at 3¢ | 2505 | 3% | -$9,274.20 | -87% | 49 sec |
| Sell at 5¢ | 1670 | 2% | -$9,137.65 | -86% | 63 sec |
| Sell at 10¢ | 1001 | 1% | -$8,799.84 | -83% | 65 sec |
| Sell at 25¢ | 547 | 1% | -$8,104.58 | -76% | 80 sec |
| Sell at 50¢ | 348 | 0% | -$7,300.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5012 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28853 | 149 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21455 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32801 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5768 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5759 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5748 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5746 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5744 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5740 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5707 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5700 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5694 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3029 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3027 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2957 | 12 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2697 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2648 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2613 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2550 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2545 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2521 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2459 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2155 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2034 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1659 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 422 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44560 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43575 | 153 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6932 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7791 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12456 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16741 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7626 | 32 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21289 | 104 | 4% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,355 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 4:29:29 PM | NEAR | UP | 31 sec | -0.548% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:29:14 PM | NATGAS | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:14 PM | XRP | UP | 46 sec | -0.472% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:29:14 PM | HYPE | DOWN | 46 sec | +0.124% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:29:14 PM | EURUSD | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:29:14 PM | ZEC | UP | 46 sec | -0.991% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:28:04 PM | SILVER | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:28:04 PM | BTC | UP | 1.9 min | -0.357% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:27:48 PM | SOL | UP | 2.2 min | -0.412% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:27:28 PM | ETH | UP | 2.5 min | -0.332% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:26:56 PM | DOGE | UP | 3.0 min | -0.498% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:26:40 PM | BNB | UP | 3.3 min | -0.408% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:14:59 PM | USDJPY | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:14:38 PM | EURUSD | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:14:06 PM | ZEC | UP | 54 sec | -1.221% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:12:44 PM | USDCAD | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:50 PM | ETH | UP | 3.2 min | -0.576% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:50 PM | DOGE | UP | 3.2 min | -0.753% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:35 PM | BTC | UP | 3.4 min | -0.756% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:15 PM | NEAR | UP | 3.7 min | -1.410% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:15 PM | XRP | UP | 3.7 min | -0.874% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:15 PM | SOL | UP | 3.7 min | -1.022% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:15 PM | BNB | UP | 3.7 min | -0.814% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:15 PM | HYPE | UP | 3.7 min | -1.137% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:11:15 PM | GBPUSD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:10:07 PM | AUDUSD | DOWN | 4.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/22 3:59:55 PM | USDJPY | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:59:55 PM | AUDUSD | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:59:39 PM | ZEC | DOWN | 21 sec | +0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:58:09 PM | HYPE | DOWN | 1.9 min | +0.930% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
