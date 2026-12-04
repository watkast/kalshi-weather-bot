# 15-Minute 1¢ Study

*Updated Fri Dec 4, 12:25 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5313 finished bets | 1% | $208.00 | +36% | +3.91¢ | $90.50 / $117.50 |

*Expect about **79 buys a day** (~$11.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5031 | $96.75 | +18% |
| Volatility model ≥ 2%, hold to the close | 9890 | $1.65 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5313 | -$50.75 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72856 | 72805 | 267 (0%) | 1.07% | -$5,066.70 (-58%) | Hold to the close: -$5,066.70 (-58%) |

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
| Volatility model | 42940 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42940 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42940 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42940 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9890 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5313 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3078 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8233 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5031 | 45 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3281 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17613 | 117 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12278 | 96 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8149 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43152 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17349 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12304 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72805 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,066.70 | -58% | — |
| Sell at 2¢ | 2991 | 4% | -$7,705.04 | -88% | 47 sec |
| Sell at 3¢ | 2017 | 3% | -$7,696.07 | -87% | 49 sec |
| Sell at 5¢ | 1361 | 2% | -$7,570.05 | -86% | 63 sec |
| Sell at 10¢ | 831 | 1% | -$7,282.09 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,723.13 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,090.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3849 | 18 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 23596 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18065 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27282 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4833 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4813 | 16 | 5% | 2% | -57% | -89% | -88% |
| SOL | 4810 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4801 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4800 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4795 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4771 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4766 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4763 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2550 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2540 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2496 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2262 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2223 | 7 | 2% | 1% | -71% | -92% | -91% |
| GBPUSD | 2158 | 8 | 3% | 1% | -65% | -96% | -95% |
| COPPER | 2141 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2122 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2096 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2051 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1704 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1590 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1213 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 591 | 2 | 3% | 1% | -68% | -79% | -77% |
| 30YRRATE | 554 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 541 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 537 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 123 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37033 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35772 | 128 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6227 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6833 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10682 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13619 | 59 | 7% | 3% | -50% | -86% | -85% |
| Over 0.5% | 5776 | 25 | 7% | 3% | -55% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18070 | 54 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,125 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 12:14:31 AM | EURUSD | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:14:13 AM | ZEC | UP | 46 sec | -0.361% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:57 AM | SOL | UP | 62 sec | -0.322% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:57 AM | NEAR | UP | 62 sec | -0.567% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:41 AM | COPPER | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:25 AM | NATGAS | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:51 AM | GOLD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:51 AM | ETH | UP | 2.1 min | -0.328% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:35 AM | DOGE | UP | 2.4 min | -0.534% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:35 AM | AUDUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:35 AM | BTC | UP | 2.4 min | -0.641% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:18 AM | HYPE | DOWN | 2.7 min | +0.733% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:01 AM | USDCAD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:11:29 AM | SILVER | UP | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:11:12 AM | BNB | UP | 3.8 min | -0.694% | 0¢ | ❌ Lost | $0.00 |
| 12/4 12:10:56 AM | XRP | UP | 4.1 min | -0.688% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:10:24 AM | PALLADIUM | UP | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 11:59:36 PM | GOLD | UP | 23 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/3 11:59:36 PM | EURUSD | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:59:20 PM | WTI | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:59:04 PM | BRENT | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:58:44 PM | SILVER | UP | 75 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/3 11:58:28 PM | USDCAD | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:58:12 PM | GBPUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:58:12 PM | NATGAS | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:57:56 PM | USDJPY | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:56:49 PM | AUDUSD | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:54:34 PM | ZEC | UP | 5.4 min | -2.283% | 1¢ | ❌ Lost | -$0.15 |
| 12/3 11:54:34 PM | SOL | UP | 5.4 min | -1.327% | 0¢ | ❌ Lost | -$0.15 |
| 12/3 11:54:34 PM | ETH | UP | 5.4 min | -1.346% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
