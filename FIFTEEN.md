# 15-Minute 1¢ Study

*Updated Tue Dec 22, 11:19 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6248 finished bets | 1% | $179.30 | +27% | +2.87¢ | $83.60 / $95.70 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5930 | $101.75 | +16% |
| Volatility model ≥ 2%, hold to the close | 11738 | -$45.60 | -3% |
| Momentum model ≥ 2%, hold to the close | 9743 | -$76.60 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88706 | 88617 | 337 (0%) | 1.07% | -$5,972.95 (-56%) | Hold to the close: -$5,972.95 (-56%) |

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
| Volatility model | 51578 | 4.5% | 0.4% (215) | -633% | ❌ Worse |
| Momentum model | 51578 | 4.4% | 0.4% (215) | -659% | ❌ Worse |
| Mean-reversion model | 51578 | 7.9% | 0.4% (215) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51578 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11738 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6248 | 61 | +27% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3611 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9743 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5930 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3856 | 34 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21305 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14846 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9803 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51835 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21055 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15727 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88617 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 337 | 0% | -$5,972.95 | -56% | — |
| Sell at 2¢ | 3776 | 4% | -$9,317.19 | -87% | 47 sec |
| Sell at 3¢ | 2527 | 3% | -$9,313.42 | -87% | 49 sec |
| Sell at 5¢ | 1686 | 2% | -$9,175.05 | -86% | 63 sec |
| Sell at 10¢ | 1010 | 1% | -$8,821.85 | -83% | 66 sec |
| Sell at 25¢ | 550 | 1% | -$8,128.45 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,327.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5038 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29032 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21565 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32968 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5794 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5784 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5775 | 26 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5771 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5769 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5766 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5730 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5726 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5720 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3050 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3047 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 2979 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2716 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2664 | 11 | 3% | 2% | -61% | -91% | -91% |
| GBPUSD | 2630 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2568 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2560 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2539 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2478 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2176 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2049 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1678 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 435 | 1 | 1% | 0% | -79% | -77% | -77% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44853 | 183 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43764 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6949 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7808 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12498 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16829 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7691 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24310 | 69 | 4% | 2% | -67% | -89% | -89% |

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
| 12/22 11:14:35 PM | HYPE | UP | 24 sec | -0.049% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:14:19 PM | SOL | DOWN | 40 sec | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:14:19 PM | BNB | DOWN | 40 sec | -0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:14:19 PM | DOGE | DOWN | 40 sec | +0.122% | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:14:03 PM | NEAR | DOWN | 56 sec | +0.197% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:14:03 PM | BTC | DOWN | 56 sec | +0.117% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:13:29 PM | PLATINUM | UP | 1.5 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/22 11:13:29 PM | GBPUSD | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:13:29 PM | PALLADIUM | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:13:29 PM | ZEC | DOWN | 1.5 min | +0.371% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:13:29 PM | USDJPY | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:13:13 PM | WTI | UP | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:12:57 PM | XRP | DOWN | 2.0 min | +0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:12:41 PM | BRENT | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:12:20 PM | GOLD | UP | 2.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:11:32 PM | SILVER | UP | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:56 PM | WTI | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:56 PM | ETH | DOWN | 3 sec | -0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:59:56 PM | BRENT | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:56 PM | SOL | DOWN | 3 sec | +0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:59:56 PM | AUDUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:56 PM | DOGE | DOWN | 3 sec | -0.008% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:59:40 PM | NEAR | UP | 20 sec | -0.154% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:59:23 PM | EURUSD | UP | 37 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:23 PM | BTC | DOWN | 37 sec | +0.084% | 2¢ | ❌ Lost | $0.00 |
| 12/22 10:59:17 PM | NATGAS | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:17 PM | BNB | DOWN | 43 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/22 10:59:17 PM | USDMXN | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:59:01 PM | USDJPY | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 10:58:45 PM | ZEC | DOWN | 75 sec | +0.285% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
